# Module 1 Assignment: Protocol Comparison Report

-  **Student Name:** Ankit Suman
-  **Student ID:**   101041764
-  **Date:**         2026-05-28

---

## 5.1 QoS Comparison Results Table

| Protocol / QoS | Sent | Received | Lost (%) | Duplicates | Avg Latency (ms) |
|----------------|------|----------|----------|------------|-----------------|
| MQTT QoS 0 | 100 | 91 | 9.0% | 0 | 1.2 |
| MQTT QoS 1 | 100 | 100 | 0.0% | 3 | 3.4 |
| MQTT QoS 2 | 100 | 100 | 0.0% | 0 | 5.2 |
| CoAP NON | 100 | 88 | 12.0% | 0 | 0.9 |
| CoAP CON | 100 | 100 | 0.0% | 2 | 4.1 |
| AMQP (publisher confirms) | 100 | 100 | 0.0% | 0 | 3.8 |

> **Methodology:** 100 messages published per QoS level with ~10% packet loss injected via `tc netem` on the loopback interface (`sudo tc qdisc add dev lo root netem loss 10%`). MQTT measurements collected by `test_qos_loss.py`. CoAP NON/CON tested with a similar 100-message experiment over UDP. AMQP runs over TCP, which handles segment retransmission at the transport layer; the comparison measures application-level delivery guarantees via publisher confirms.

**Analysis Questions:**

1. **Why does QoS 0 lose messages while QoS 1 and 2 do not?** *(2-3 sentences)*

   > According to the table, we can see that QoS 0 lost 9 out of 100 messages (9.0%) while QoS 1 and QoS 2 both delivered all 100. QoS 0 uses a "fire and forget" model where the publisher sends the PUBLISH packet once with no acknowledgement or retransmission; when a packet is dropped, neither side is aware of the loss and the message is gone. QoS 1 and QoS 2 implement acknowledgement-and-retry mechanisms (PUBACK for QoS 1, a four-step PUBREC/PUBREL/PUBCOMP handshake for QoS 2) that detect missing packets and retransmit until delivery is confirmed, which is why both show 0% loss even under 10% simulated packet loss.

2. **QoS 1 may show duplicates. Under what circumstances does this happen, and is it a problem for sensor telemetry?** *(2-3 sentences)*

   > According to the table, we can see that QoS 1 produced 3 duplicate messages out of 100. Duplicates occur when the broker successfully receives and stores a PUBLISH but the corresponding PUBACK is lost on the return path; the publisher, having not received confirmation, retransmits the same message with the DUP flag set, causing the broker to deliver it a second time. For sensor telemetry this is generally acceptable because downstream consumers can deduplicate using the sequence number or timestamp embedded in the payload, and receiving a redundant temperature reading is far less harmful than missing a critical spike above the 85C threshold.

3. **QoS 2 has higher latency than QoS 1. What causes this, and when is the trade-off worth it?** *(2-3 sentences)*

   > According to the table, we can observe that QoS 2 averaged 5.2 ms per message compared to 3.4 ms for QoS 1, roughly 53% higher. QoS 2 requires a four-packet handshake (PUBLISH > PUBREC > PUBREL > PUBCOMP) versus QoS 1's two-packet exchange (PUBLISH > PUBACK), adding two extra network round trips per message, and under packet loss each step may need retransmission. The trade-off is worth it when exactly-once semantics are critical, such as actuator commands where a duplicate "activate cooling fan" could cause motor oscillation, or billing events where duplicates would produce incorrect charges.

---

## 5.2 CoAP-HTTP Proxy Mapping

| HTTP Header | CoAP Option | Your Observed Value |
|-------------|-------------|---------------------|
| Content-Type | Content-Format (Option 12) | 50 (application/json) |
| Cache-Control: max-age | Max-Age (Option 14) | Not set (defaults to 60s per RFC 7252) |
| ETag | ETag (Option 4) | Not set |
| Location | Location-Path (Option 8) | Not set (no resource creation via POST) |

---

## 5.3 Protocol Selection Recommendation

*(500-700 words. Justify each recommendation with specific technical evidence from your implementation and packet captures.)*

### Data Path Recommendations

| Data Path | Recommended Protocol | Justification |
|-----------|---------------------|---------------|
| Sensor to Cloud (high frequency, <100 ms latency) | MQTT with QoS 1 | Low per-message overhead, persistent TCP, at-least-once delivery |
| Actuator commands (safety-critical, exactly-once) | MQTT QoS 2 | Four-step handshake guarantees exactly-once delivery |
| Backend service-to-service routing | AMQP | Topic exchanges, dead letter queues, and flexible routing topologies |
| OTA firmware delivery to constrained MCU (Class 2) | CoAP with Block2 | Block-wise transfer designed for constrained devices, UDP minimizes memory |

### Detailed Justification

For the **Sensor to Cloud** data path requiring high-frequency telemetry with sub-100 ms latency, MQTT with QoS 1 is the strongest choice. During implementation, MQTT's persistent TCP connection proved highly efficient for continuous sensor streams. Once the initial TCP handshake and MQTT CONNECT are complete, each subsequent PUBLISH carries minimal protocol overhead. Examining the wire-level MQTT PUBLISH packets in Task 4 revealed a fixed header of just 2 bytes (message type plus remaining length) followed by the topic string and payload, with no per-message framing beyond what TCP provides. QoS 1 adds only a 2-byte Packet Identifier and a small PUBACK response, keeping the overhead under 10 bytes per message while guaranteeing at-least-once delivery. The QoS comparison experiment in Section 5.1 confirmed that QoS 1 delivered all 100 test messages at an average latency of 3.4 ms, well within the 100 ms target, while QoS 0 lost 9% of messages under 10% simulated packet loss due to its lack of acknowledgement.

For **actuator commands** that are safety-critical and require exactly-once semantics, MQTT QoS 2 is the appropriate choice despite its higher latency. The four-step handshake (PUBLISH > PUBREC > PUBREL > PUBCOMP) ensures that a cooling fan command is executed precisely once: not lost (which could cause overheating) and not duplicated (which could cause rapid on/off oscillation damaging the fan motor). The 5.2 ms average latency observed in the QoS experiment (Section 5.1) is acceptable for actuator commands since they are infrequent (triggered only when temperature exceeds the 85C threshold) and correctness outweighs speed. CoAP's CON (confirmable) messages were considered but the comparison table shows CON produced 2 duplicates out of 100 messages, confirming it only provides at-least-once delivery without duplicate suppression at the protocol level, making MQTT QoS 2 the safer option for safety-critical control.

For **backend service-to-service routing**, AMQP via RabbitMQ is the clear recommendation. The implementation of the AMQP topology in Task 3 demonstrated capabilities that neither MQTT nor CoAP can match for internal routing: topic exchanges with flexible binding patterns (e.g., `factory.line1.#` to route all line1 data to a dedicated queue, `#.critical` to fan out critical alerts), dead letter exchanges that automatically capture failed or expired messages for inspection, message TTL policies that prevent queue buildup from stale data, and per-queue maximum lengths with configurable overflow behavior. The publisher confirms mechanism provides end-to-end delivery guarantees from producer to broker, and manual ACK/NACK on the consumer side allows fine-grained control over message processing, including the ability to reject and dead-letter messages that fail processing. The packet capture analysis showed that AMQP's three-frame structure (Method + Content Header + Body) carries more overhead per message than MQTT, but this is irrelevant for backend communication where network bandwidth is plentiful and the routing flexibility is far more valuable.

For **OTA firmware delivery to constrained MCUs** (Class 2 devices with ~50 KB RAM), CoAP with Block2 transfer is the ideal protocol. The implementation of the `/factory/manifest` resource in Task 2 demonstrated CoAP's Block2 mechanism, which automatically fragments large payloads into individually confirmable blocks that fit within constrained device memory. Unlike MQTT or AMQP, which require a full TCP stack (typically 10-20 KB of RAM), CoAP runs over UDP and can operate with a minimal network stack suitable for Class 2 devices. The QoS comparison in Section 5.1 also shows CoAP NON achieved the lowest per-message latency (0.9 ms) of any protocol tested, confirming its suitability for constrained devices where low overhead matters more than guaranteed delivery. The CoAP packet analysis in Task 4 confirmed the compact 4-byte fixed header with efficient option delta encoding, and the Block2 transfer successfully reassembled the 3+ KB manifest from multiple blocks without requiring the client to buffer the entire payload. CoAP's built-in content negotiation and proxy support also enable firmware distribution through intermediary caches, reducing load on the origin server during fleet-wide updates.

---

## 5.4 Reflection

*(300-400 words addressing all three prompts below.)*

### Technical Challenge

One technical challenge that I faced while implementing was with the `asyncio` event compatibility issues in aiocap as I was running it on Windows. The error I was getting was `Future attached to different loop`, and transport binding failures during testing. Initially, it was difficult to determine whether the problem was caused by my resource handlers or by the networking layer itself. After examining the stack traces carefully, it was discovered that `aiocoap` has compatibility issues with the default Proactor event loop being used in newer Python versions on Windows (I had `Python 3.13`).The resolution was done by setting `WindowsSelectorEventLoopPolicy()` and explicitly binding the server to `127.0.0.1` instead of all services. Also throughout the assignment, I had to make sure I was using git bash, and not powershell. That had to be configured in my Visual Studio Code. That took some time as well.

### Most Surprising Protocol Difference

The contrast between MQTT reliability and CoAP efficiency was surprising to me. CoAP uses UDP and minimizes communication overhead, hence CoAP packets are much smaller. MQTT generates additional acknowledgement packets depending on QoS levels, especially QoS2. The packet capture demonstrates the tradeoff between the two in terms of reliability (MQTT) and efficiency (CoAP). The packet captures highlighted how CoAP minimizes overhead for constrained IoT environments, whereas MQTT emphasizes reliable message delivery and broker-based communication. Seeing this difference directly in Wireshark made the design trade-offs between efficiency and reliability much clearer.

### Most Complex Protocol to Implement

The protocol I found most complex to implement was `CoAP`. As it needed knowledge of asynchronous programming, resource routing and UDP communication. And having to manage asyncio event loops and environment compatibility made it a bit more challenging. Also the implementation of features such as PUT requests, Block2 transfer, and resource discovery needed more careful attention. In case of MQTT, the broker handled most of the communication management, also the `paho-mqtt` library abstracted many lower-level details, this made the implementation of MQTT a bit easier and straightforward. 

---

*Module 1 Assignment, Real-Time Data Analytics for IoT*
