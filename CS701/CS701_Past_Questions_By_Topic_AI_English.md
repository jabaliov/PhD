---
title: "CS701 Past Questions by Topic"
language: en
course: CS701
document_type: question_bank
answer_key_included: false
question_count: 81
recurrence_document_count: 7
priority_basis: concept_recurrence_across_distinct_documents
priority_scale:
  very_high: "4 or more documents"
  high: "3 documents"
  medium: "2 documents"
  low: "1 document"
image_paths: relative
---

# CS701 — Past Questions by Topic

A collection based on past questions and practice assignments from different academic years. Questions are grouped by the closest relevant textbook section, without answers. Original terminology and answer options are preserved where readable. Some short notes are recollections rather than complete exam questions.

> **Figures:** Upload all PNG files from the ZIP `images/` folder to `CS701/images/`. The Markdown uses relative image paths.

> **Update:** Homework 2 contributed 29 additional questions (5G Q1–17 and Cloud Q18–29). TCP Q30–31 were already included and are not duplicated.

## Priority methodology (for humans and AI)

- **Very High** = equivalent question or concept appears in **4 or more of 7 documents**.
- **High** = **3 of 7 documents**.
- **Medium** = **2 of 7 documents**.
- **Low** = **1 of 7 documents**.
- Count each distinct document at most once per concept, even if it contains multiple similar questions. Similar concepts may use different wording; the score is **concept-level recurrence**, not exact-text duplication.
- These are **study-priority heuristics**, not predicted exam probabilities or official difficulty ratings.
- Preserve original questions and options verbatim. Treat abbreviated recollections as prompts, not verified full exam wording.
- For AI use: headings beginning with `###` identify individual records; the immediately following HTML comment contains structured metadata. Images use paths relative to this file. Never infer the contents of a missing image. Do not treat any question as having a supplied answer.


## Reading references

- **TCP:** [End-to-End TCP](https://book.systemsapproach.org/e2e/tcp.html) — sections 5.2.1, 5.2.4, 5.2.5, 5.2.6; [TCP Congestion Control](https://book.systemsapproach.org/congestion/tcpcc.html) — sections 6.3–6.3.3.
- **SDN:** [SDN Architecture](https://sdn.systemsapproach.org/arch.html) — sections 3.1–3.5.
- **5G:** [5G book](https://5g.systemsapproach.org/) — Overview, Radio Transmission, Radio Access Network, Mobile Core, Identity Management, Functional Components, User Plane.
- **Cloud:** [5G / Cloud book index](https://5g.systemsapproach.org/) — Cloud Technology, Hardware Platform, Software Building Blocks, Switching Fabric, Edge Cloud, Hybrid Cloud. Confirm the edition's exact chapter URLs using its table of contents.

# TCP

## 5.2.1 End-to-End Issues

### Q1 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q001; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 5.2.1 End-to-End Issues; -->

Q[1] What setting do Source and Destination end devices agree on during a
TCP connection establishment phase?

### Q2 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q002; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.2.1 End-to-End Issues; -->

Q[2] In TCP connection management is connection establishment the
 only function it manages?

### Q5 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q003; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.2.1 End-to-End Issues; -->

[5] Explain how can a TCP connection be fully utilized (keeping the pipe
full)?

### Prompt 9 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q004; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 5.2.1 End-to-End Issues; -->

-TCP header: what parts do end devices agree on?

## 5.2.4 Sliding Window Revisited

### Q3 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q005; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.2.4 Sliding Window Revisited; -->

Q[3] Consider a wide area network in which two hosts, X1 and Y2, are
 connected through an 80 km communication link with a data speed of 1
 Gb/s. Host X1 wants to transfer a file of size 1 MB while host Y2 has a
 receive buffer with a capacity of 500 KB. Host X1 starts the three-way
 handshake and sends a SYN segment, where the initial sequence number is
 300 and MSS = 3,000 byte, and host Y2 replies with an initial sequence
 number of 1500 and MSS = 1,000 byte.

 2-1] Sketch the sequence of segment exchange, starting with host X1 sending
 data at time =0 and window size = 2 segments. Assume that host Y2 delivers the
 received data to the application once its buffer is full and that it sends an ACK
 every four segments.
 [Note: the flow diagram needed is similar to the one in book Figure 130.Then apply the sliding
 window technique to send all the file segments see section 5.2.4]

    2-2] In this scenario will the receive buffer in host Y2 get full? How many times?
 Will this add more delay to the file transmission?

## 5.2.5 Triggering Transmission

### QUESTION 9 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q006; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 5.2.5 Triggering Transmission; -->

The TCP protocol running on a host was configured to immediately send
      any bytes received from an application to its destination. TCP will send
      the bytes to the destination even if they did not complete one MSS. This
        will cause the problem known as ______________________ to occur.
- I. Destination overwhelming.
- II. Nagle’s problem.
- III. Silly Window Syndrome.
- IV. Congestion.

### Q6 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q007; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 5.2.5 Triggering Transmission; -->

[6] What is the relationship between Silly Window Syndrome and Nagle’s
Algorithm?

### Q7 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q008; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.2.5 Triggering Transmission; -->

[7] Can a TCP-sender inform the TCP-receiver how to break the stream of
bytes into records? Explain your answer.

## 5.2.6 Adaptive Retransmission

### QUESTION 7 — Priority: Very High (4/7 documents)
<!-- question_id: CS701-Q009; priority: very_high; recurrence_documents: 4; total_documents: 7; recurrence_basis: concept; section: 5.2.6 Adaptive Retransmission; -->

TCP uses an adaptive retransmission mechanism to calculate
      the timeout value for a TCP connection’s timer. This mechanism takes
       into consideration an important factor which is______________________.
- I. Host congestion.
- II. variance in recorded round trip times.
- III. Estimated round trip time.
- IV. Destination buffer size.

### QUESTION 10 — Priority: Very High (4/7 documents)
<!-- question_id: CS701-Q010; priority: very_high; recurrence_documents: 4; total_documents: 7; recurrence_basis: concept; section: 5.2.6 Adaptive Retransmission; -->

In calculating TCP timeout timers for adaptive retransmissions
      the sampleRTT measure is used. However, retransmission RTTs are not
      sampled because_____________________.
- I. Arriving acknowledgements are sampled randomly.
- II. Retransmitted segments do not get acknowledgements.
- III. Sampling all transmissions is an overhead.
- IV. Arriving acknowledgements are difficult to pair with the correct sent
        segment (original / copy) (i.e. you don’t know which segment it ACKs).

### Q2 — Priority: Very High (4/7 documents)
<!-- question_id: CS701-Q011; priority: very_high; recurrence_documents: 4; total_documents: 7; recurrence_basis: concept; section: 5.2.6 Adaptive Retransmission; -->

Q[2] During an active TCP connection TCP is periodically calculating the timeout
timer value using Jacobson/Karels algorithm. The round-trip times for each
segment/ack pairs are recorded. After the third RTT sample was collected the
estimated RTT was = 96 and deviation was = 32. The newest RTT samples are
listed in the table below. Answer the following questions:  [3 Marks]
[Note: if you need to use alpha and delta then set them to the following values alpha = 0.9
and delta = 0.8 all other constants use the typical and commonly used values from the
book.]

                                              Table 1: Sample RTTs

                 Segment/ ACK pair #    Round-Trip Time (RTT)
                         4                 200ms
                         5                 200ms

(a) Calculate the current timeout value (after third RTT sample). [0.5]
[Note: show your work]
 (b) Calculate the newest timeout value (after fifth RTT sample). [0.5]
[Note: show your work]
 (c) Based on the calculated timeout values is the network getting congested
(explain)? [1]

 (d) what is the advantage of using adaptive algorithms to calculate timeout
values?[1]

### Q4 — Priority: Very High (4/7 documents)
<!-- question_id: CS701-Q012; priority: very_high; recurrence_documents: 4; total_documents: 7; recurrence_basis: concept; section: 5.2.6 Adaptive Retransmission; -->

Q[4] TCP is monitoring an active connection and collecting the necessary
 data to calculate the timeout timer adaptively (i.e. it uses the adaptive
 retransmission mechanism). The connection has the round-trip times for
 segment/ack pairs collected as shown in table below. Answer the following
 questions:
 [Note: if you need to use alpha and delta then set them to the following values alpha = 0.9
 and delta = 0.8 all other constants use the typical and commonly used values from the
 book.]
                                             Table 1: Sample RTTs

                     Segment/ ACK pair #   Round-Trip Time (RTT)
                                     1                 100ms
                             2                 100ms
                             3                500ms
                            4                400ms
                              5                 100ms

    (a)    Calculate the timeout value using the latest adaptive retransmission
    mechanism.

  (b)    Is there a need to double the calculated timeout, explain your answer?

## 6.3 TCP Congestion Control

### Q11 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q013; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 6.3 TCP Congestion Control; -->

Q[11] Study the TCP trace in the figure below answer the following:

![TCP congestion-control trace](images/tcp-q11-congestion-trace.png)

        11-1] Extract the time intervals representing slow start on startup, slow
        start after timeout.

        11-2] Explain what is going on from T = 0.5 to T = 1.9.

       11-3]At T = 2 what happened?

       11-4]Does this trace show fast retransmission and fast recovery?

### Prompt 11 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q014; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 6.3 TCP Congestion Control; -->

-Adaptive congestion control figure: trace algorithms and their actions.

### Prompt 14 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q015; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 6.3 TCP Congestion Control; -->

-Adaptive congestion control algorithm formula and final results.

### Prompt 15 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q016; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 6.3 TCP Congestion Control; -->

-Sign of congestion.

## 6.3.1 Additive Increase/Multiplicative Decrease

### Prompt 17 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q017; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 6.3.1 Additive Increase/Multiplicative Decrease; -->

-AIMD , decreased CW to the half.

## 6.3.2 Slow Start

### Q3 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q018; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 6.3.2 Slow Start; -->

Q[3] Assume that a TCP protocol connection is successfully established. The
source of this connection will send a large file to the receiver. This TCP
connection will provide the congestion control service. The congestion window
will start with default value (1 segment) and increase non-linearly. Answer the
following questions.                                          [4 Marks]
[Note: In all cases, you should provide a short justification for your answer.]

    (a) TCP provides (3) congestion control methods, is the method mentioned in

      the scenario the best and only choice to use for TCP connections?

   (b) When will TCP use the Slow start method and why?

   1- Why is the extra variable (congestion threshold) needed in TCP congestion

      control?

   2- Assume the TCP connection in our scenario does not apply the (3) duplicate

     ACK rule, how will this affect the functionality of congestion control.

### Q8 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q019; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 6.3.2 Slow Start; -->

Q[8] Study the TCP protocol flow diagram shown in figure 1 below that
 represents the segment exchange between source “A” and destination
 “B”. Then complete the missing information in the scenario description
 sentences

Figure 1: An Active TCP Connection

![Figure 1: An Active TCP Connection](images/tcp-q8-active-connection.png)

              8-1] Was the connection established successfully? Explain which
           segments are involved in the connection establishment phase.

slow start ,8-2]first Explainattempt?whereIf notallwhatdataproblemsegmentsoccurreddeliveredandsuccessfullyhow was it solved?from the
then put buffer size=1
             8-3] At the source host (A) what was the maximum window size
            reached? And why?

             8-4] Explain the Congestion control algorithm activated in the shown
            connection.

## 6.3.3 Fast Retransmit and Fast Recovery

# SDN

## 3.1 Software Stack

### Q1 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q020; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 3.1 Software Stack; -->

[1] Discuss one problem that SDN solved for network operators.  The computing industry was historically structured as a vertical market. This meant that a

### Q2 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q021; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 3.1 Software Stack; -->

[2] In the slides SDN was defined as “A network in which the control plane is physically separate from the forwarding plane, and a single control plane controls several forwarding devices.”, What does this definition imply? Explain your answer.

### Q3 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q022; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 3.1 Software Stack; -->

[3] What benefits did SDN gain from the transformation of the vertical mainframe?

### Q2 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q023; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 3.1 Software Stack; -->

[Q2] Give one problem that SDN solved for network operators.

### Prompt 7 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q024; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 3.1 Software Stack; -->

-How 5G integrated with SDN , advantages, who benefited most.

### Prompt 10 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q025; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 3.1 Software Stack; -->

-SDN software stack figure: What is the component that responsible for control plane ? explain one of the roles of this component.

## 3.2 Bare-Metal Switch

## 3.3 Switch OS

## 3.4 Network OS

## 3.5 Leaf-Spine Fabric

### Q4 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q026; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 3.5 Leaf-Spine Fabric; -->

[4] Explain what is the relation between SD-Fabric and leaf-spine fabric? Next briefly describe what is the role played by SD-Fabric in the SDN architecture?

# 5G

## 2.1 Overview

### Homework 2 — Q1 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q027; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.1 Overview; -->

What is the role of the 3rd Generation Partnership Project (3GPP) in mobile cellular networks?
        Explain the significance of 3GPP Release 15 in the evolution of 5G.

### Homework 2 — Q2 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q028; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.1 Overview; -->

In the 5G mobile cellular network architecture, what is the backhaul network, and what role does it
        play? Does 3GPP prescribe how the backhaul network must be implemented? Justify your answer.

### Homework 2 — Q3 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q029; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.1 Overview; -->

-Essay 150 Words- The 3GPP and O-RAN Alliance both contribute to the development of mobile
         cellular networks. Explain their respective roles and discuss why opening the Radio Access Network
       (RAN) is important for reducing vendor lock-in and encouraging innovation.

### Homework 2 — Q4 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q030; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.1 Overview; -->

-Essay 150 Words- Refer to Figure 1 in Chapter 1, which illustrates the architecture of a global mobile
       network. Explain how mobile traffic is aggregated from base stations and connected to the
       backbone network. Discuss how this architecture supports both large nationwide Mobile Network
       Operators (MNOs) and smaller regional operators.

### Homework 2 — Q5 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q031; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.1 Overview; -->

What is User Equipment (UE) in a 5G cellular network? Give three examples of UE devices and
        explain how a UE interacts with the Radio Access Network (RAN) and the Mobile Core to obtain
       network connectivity.

### Homework 2 — Q6 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q032; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.1 Overview; -->

Does the term "Private 5G" mean that 5G technology is intended exclusively for private
        organizations and cannot be used by public mobile network operators, such as Saudi Telecom
      Company (STC)? Explain your answer.

### Homework 2 — Q11 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q033; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.1 Overview; -->

Referring to Figure 1, explain how the Radio Access Network (RAN), backhaul network, and Mobile
       Core work together to provide connectivity for Internet of Things (IoT) devices. Identify and explain
      two of the target capabilities of 5G for supporting Massive IoT applications, as described in the
        introduction to Chapter 1.

![Figure — 5G cellular network](images/5g-mobile-cellular-network.png)


## 2.2 Radio Transmission

## 2.3 Radio Access Network

### Homework 2 — Q7 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q034; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.3 Radio Access Network; -->

In 5G cellular networks, the base station forwards both control-plane and user-plane packets
      between the Mobile Core and the UE. Are handover-related control messages handled in the same
      manner? Explain your answer.


### Q5 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q035; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.3 Radio Access Network; -->

[5] In 5G cellular networks, the base station forwards both control and user plane packets between the Mobile Core and the UE. Does this include handover messages? Explain your answer.

### Q6 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q036; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.3 Radio Access Network; -->

[6] In the 5G mobile cellular networks architecture what is the backhaul network? What role does it play and is it part of the 3GPP standards?

### Q1 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q037; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.3 Radio Access Network; -->

[Q1] In 5G cellular networks, the base station forwards both control and user

plane packets between the Mobile Core and the UE. Does this include handover

messages? Explain your answer.

## 2.4 Mobile Core

### Homework 2 — Q8 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q038; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.4 Mobile Core; -->

Referring to the per-UE connection sequence illustrated in Figure 13 in Chapter 2, explain why it is
       necessary to maintain the secure control channel between the UE and the Core-CP after user-plane
        connectivity has been established.

### Homework 2 — Q9 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q039; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.4 Mobile Core; -->

-Essay 150 Words- Referring to Figure 13 in Chapter 2 and the Mobile Core functional components
       described in Section 5.2, explain the roles of the relevant 5G Core functions in establishing:
         (1)   The secure control-plane channel between the UE and the Mobile Core.
         (2)   The user-plane connectivity between the UE and the external network.

### Homework 2 — Q10 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q040; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.4 Mobile Core; -->

-Essay 150 Words- A user activates a new mobile device and connects it to a 5G cellular network.
        Identify and explain three essential services provided by the Mobile Core to support the device's
        connectivity. For each service, state its purpose and explain why it is necessary.

### Homework 2 — Q14 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q041; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.4 Mobile Core; -->

-Essay 150 Words- The 5G Mobile Core adopts a Service-Based Architecture (SBA) consisting of
        multiple functional components. Explain how separating the Mobile Core into distinct control-plane
      and user-plane functions supports scalability and flexibility. In your answer, discuss the roles of the
      AMF, SMF, and UPF.


### Prompt 16 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q042; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.4 Mobile Core; -->

-5GC , and functions of control plan.

## 5.1 Identity Management

### Homework 2 — Q12 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q043; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.1 Identity Management; -->

Explain the difference between the International Mobile Subscriber Identity (IMSI) and an IP
       address in a mobile cellular network. What is the purpose of each identifier?

### Homework 2 — Q13 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q044; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.1 Identity Management; -->

Why does a mobile cellular network need to maintain both static subscriber information and
       dynamic device-location information? Explain how these two types of information support mobile
        connectivity.


### Q7 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q045; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 5.1 Identity Management; -->

[7] Referring to the 5G per-UE connection sequence discussed in the book, explain why does the secure control channel between the UE and the Core-CP 2 remains available? (See Figure 13 in the Web version of the book)

### Prompt 1 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q046; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 5.1 Identity Management; -->

Referring to the 5G per-UE connection sequence discussed in the book, explain why does the secure control channel between the UE and the Core-CP 2 remains available? (See Figure 13 in the Web version of the book)

## 5.2 Functional Components

### Homework 2 — Q15 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q047; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.2 Functional Components; -->

What is SD-Core, and how does its use of Kubernetes-hosted containers support the
       implementation of the 5G Mobile Core?

### Homework 2 — Q16 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q048; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.2 Functional Components; -->

Why does SD-Core require an SCTP load balancer in front of multiple AMF instances? Explain the
        role of the shared backend data store in supporting these instances.


## 5.4 User Plane

### Homework 2 — Q17 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q049; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 5.4 User Plane; -->

-Essay 150 Words- The textbook describes two approaches to implementing the 5G User Plane
        Function: a software-based microservice implementation and a P4-based programmable switch
       implementation. Compare these approaches in terms of packet forwarding, scalability, and state
      management. Explain why maintaining per-UE state presents a challenge for horizontally scaling a
       software-based UPF.


# Edge Cloud

## 1.3 Cloud Technology

### Homework 2 — Q19 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q050; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Distinguish between a hyperscaler (core) cloud and an edge cloud. What are the benefits of
        building edge clouds?

### Homework 2 — Q20 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q051; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Is 5G-Connectivity-as-a-Service an essential component of every cloud or edge cloud architecture?
         Justify your answer and explain why it is included in the Aether edge cloud architecture.

### Homework 2 — Q22 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q052; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Compare the concepts of virtualization discussed in the lecture slides and disaggregation explained
         in Section 1.2 of the book. Explain how both concepts contribute to the design and operation of
      modern cloud computing systems.

### Homework 2 — Q24 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q053; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Explain the main differences between the three cloud computing service models (IaaS, PaaS and
        SaaS). Based on these differences, explain why Aether is classified as a Platform-as-a-Service (PaaS).

### Homework 2 — Q25 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q054; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Compare the roles of a hypervisor and a container runtime such as Docker in supporting cloud
       workloads. Is Kubernetes an alternative to a hypervisor? Justify your answer.

### Homework 2 — Q27 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q055; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Explain why network virtualization is important in cloud computing. Describe the roles of virtual
         links, virtual NICs (VNICs) and virtual switches (vSwitches) in supporting virtual networks over a
       shared physical infrastructure.

### Homework 2 — Q28 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q056; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Why does disaggregation increase the need for orchestration and lifecycle management in modern
       cloud computing systems?


### Prompt 8 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q057; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

-cloud platform: why we study it , two responsibilities of the components .

### Prompt 18 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q058; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3 Cloud Technology; -->

Key point in cloud is virtualization

## 1.3.1 Hardware Platform

### Homework 2 — Q18 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q059; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3.1 Hardware Platform; -->

Refer to Figure 2 below showing an example cloud, and answer the following:
         (a)   Explain why a cloud computing platform needs server racks. What is the average number of
             blades per rack, and is this number fixed across all cloud implementations? Justify your
             answer.
        (b)   Explain the role of switches in the cloud platform shown in the Figure. How are these
             switches interconnected, and what are the advantages of this switching topology?
         (c)    Explain the roles of Kubernetes and Helm in the cloud platform shown in Figure 2. Could a
             cloud computing platform be implemented without using either of these software
             technologies? Justify your answer.

![Figure — Leaf-spine cloud platform](images/cloud-leaf-spine-platform.png)


### Q3 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q060; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3.1 Hardware Platform; -->

> This question refers to two diagrams in lecture slides 11 and 58. Those original slide figures were not supplied and are therefore not reproduced.

[Q3] How does the cloud components shown in the figure titled “An Overview of
a Cloud Computing System” in slide 11 map to the cloud components shown in
figure titled “ Cloud Technology - Hardware Platform” in slide 58 (see slides of
topic 7)?

## 1.3.2 Software Building Blocks

### Q9 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q061; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 1.3.2 Software Building Blocks; -->

[9] Discuss what is the effect of disaggregation on cloud computing?

## 1.3.3 Switching Fabric

### Homework 2 — Q26 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q062; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 1.3.3 Switching Fabric; -->

Distinguish between the Round Robin and Least-Connect load balancing algorithms used in data
       center networks. Under what conditions would the Least-Connect algorithm be more suitable than
       the Round Robin algorithm? Justify your answer.


### Q8 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q063; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 1.3.3 Switching Fabric; -->

[8] Figure 1 shows the Server-routed networking scheme used in a data center network (DCN). Given the following path which two servers are communicating and where are they located? Next explain, how are the messages routed between the two servers.

## 2.1 Edge Cloud

### Homework 2 — Q29 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q064; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.1 Edge Cloud; -->

Explain how the distribution of the 5G Mobile Core control plane and user plane between the
        central cloud and the edge cloud in Aether supports local breakout. Why is local breakout beneficial
        for latency-sensitive enterprise applications?


### Q11 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q065; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.1 Edge Cloud; -->

[11] Compare between Cloud computing and Edge computing in terms of their architecture?

### Q4 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q066; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.1 Edge Cloud; -->

[Q4] Compare between Cloud computing and Edge computing in terms of their
architecture?

## 2.2 Hybrid Cloud

### Homework 2 — Q21 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q067; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->

Explain how and why a hyperscaler (core) cloud can be extended to support a hybrid cloud
        architecture.

### Homework 2 — Q23 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q068; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->

Compare the conventional centralized cloud architecture shown in Figure 3 with the Aether hybrid
       cloud architecture shown in Figure 4. Identify the main comparison criteria and use them to
      compare the two architectures.

![Figure — Traditional cloud](images/traditional-cloud.png)

![Aether hybrid cloud](images/aether-hybrid-cloud.png)


### Q10 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q069; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->

[10] Is a hybrid Cloud another instance of a hyperscale datacenter? Also, explain what is the role of an AMP in the hybrid cloud?

### Prompt 6 — Priority: High (3/7 documents)
<!-- question_id: CS701-Q070; priority: high; recurrence_documents: 3; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->

-Comparison between hybrid and hyper scale cloud.

# ⚠️ OUTSIDE — Questions beyond the specified sections

### QUESTION 1 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q071; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

A Student is watching a prerecorded lecture using his browser from a
      streaming website (e.g. Youtube). After watching the lecture for half an
      hour the browser must play the video frames stored in bytes 900K and
      up. However, his browser downloaded 890k bytes from the server. This
     means the students lecture_______________.
- I. Will continue to play until the student pauses the lecture.
- II. Will continue to play normally.
- III. Will be interrupted and the video will start from the beginning.
- IV. Will be interrupted and the video will freeze.

### QUESTION 2 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q072; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

The Internet is a packet switched network that applies the service
     model known as________________
- I. Constant Bit Rate model.
- II. Minimum 100 ms delay model.
- III. Best Effort model.
- IV. Real time model.

### QUESTION 3 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q073; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

Movies-R-US is a video streaming service that deploys a CDN network. A
     new movie is being offered to the clients of Movies-R-US which, many
       clients are waiting for its arrival. Thus, a large number of requests is
      expected to arrive at the service servers. This means Movies-R-US
       servers will______________________.
- I. be overloaded by too many concurrent requests. However, they
         maintain good response time.
- II. redirect requests to different CDN companies.
- III. be overloaded by too many concurrent requests. Since a server has a
           finite number of resources (CPU, memory, disk bandwidth, etc.).
- IV. redirect requests to different server surrogates. Thus, maintaining
        good response time and throughput.

### QUESTION 4 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q074; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

Three Applications each running on a different host, Host (A), Host (B)
     and Host (C).These applications are exchanging messages, and they
      chose transport layer UDP to communicate. The relevant addresses of
      the hosts are as follows:
       Host(A): IP = A; Port# = 2024
       Host(B): IP = B; Port# = 3042
       Host(C): IP = C; Port# = 4056
       Application running on Host (A) sends a message to the application
      running on Host(C) and also the running application on Host (B) sends a
     message to the same application on Host (C). Messages will be delivered
       to queues at________________________-
- I. Specific port on Host (C) identified by 4-part address (Source IP and
         port# & Destination IP and port#).
- II. Specific port on Host (C) identified by 2-part address (Source port# &
         Destination port#).
- III. Port# = 4056 on Host (C).
- IV. Application on Host (C) can communicate only with one application at
         a time.

### QUESTION 5 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q075; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

The main difference between queuing disciplines FIFO and Fair Queuing
        is ______________.
- I. FIFO uses different queues for every packet flow passing through its
          router. While Fair queuing uses one queue for all flows.
- II. FIFO uses one queue for all packet flows passing through its router.
         While Fair queuing uses a different queue for each flow.
- III. FIFO uses a tail drop queue for all packet flows passing through its
          router. While Fair queuing uses one queue without tail drop.
- IV. FIFO uses only one priority queue for all packet flows passing through
            its router. While Fair queuing uses one weighted queue for packet
          flows.

### QUESTION 6 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q076; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

Consider a router that is managing three flows, on which packets of
      constant size arrive at the following wall clock times:
       FlowA:1,2,4,6,7,9,10
       FlowB:2,6,8,11,12,15
       FlowC:1,2,3,5,6,7,8

        All three flows share the same outbound link, on which the router can
       transmit one packet per time unit. Assume that there is an infinite
     amount of buffer space.

      Suppose the router implements fair queuing. For each packet, give the
       wall clock time when it is transmitted by the router. Arrival
      time ties (arrive at the same time) are to be resolved in the order of A, B,
      C. At wall clock time = 2 the next packet sent will be:
- I. From Flow A @ clock time 1.
- II. From Flow B @ clock time 2.
- III. From Flow A @ clock time 2.
- IV. From Flow C @ clock time 1.

### QUESTION 8 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q077; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

A video conference application is considered a real time application
      because _____________________.
- I. it has high congestion control requirements.
- II. it has high timing requirements on data delivery.
- III. it has high security requirements.
- IV. it has high reliability requirements on data delivery.

### Q4 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q078; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

Q[4] A clothing company that has different branches in different cities has
implemented virtual private networks VPNs to allow their applications to make
their own forwarding decisions.
Briefly explain what mechanism VPNs implement to allow this feature and how
will the application messages be forwarded between end devices. [3 Marks]
[Note: You explanation should be one paragraph including important facts related to the
mechanism]

### Q9 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q079; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

Q[9] Compare between Queuing Disciplines FIFO and Fair Queuing?

### Q10 — Priority: Medium (2/7 documents)
<!-- question_id: CS701-Q080; priority: medium; recurrence_documents: 2; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

Q[10] Two users, one using Telnet and one sending files with FTP, both
       send their traffic out via router R. The outbound link from R is slow
       enough that both users keep packets in R’s queue at all times. Discuss the
         relative performance seen by the Telnet user if R’s queuing policy for these
       two flows is:

         [Consider outbound traffic only. Assume Telnet packets have 1 byte of data, FTP packets
        have 512 bytes of data, and all packets have 40 bytes of headers.]
         (a) Round-robin service.
        (b) Fair queuing.

### Q12 — Priority: Low (1/7 documents)
<!-- question_id: CS701-Q081; priority: low; recurrence_documents: 1; total_documents: 7; recurrence_basis: concept; section: 2.2 Hybrid Cloud; -->
**⚠️ OUTSIDE the specified sections**

Q[12] Compare between the two protocols RTP and UDP. Use the following
criteria. The criteria list: Type of application served, Does it perform the
demultiplexing service, finally explain if it uses sequence numbers and
why.

[Note: Do not include the RTCP protocol in the comparison]
