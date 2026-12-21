# CS701 — Collected Past Questions (Original Wording)

> Questions collected from six uploaded source files. No answers are provided. Original phrasing, technical terms, and available answer choices are preserved as closely as possible. Source errors/typos are intentionally retained. Some scanned diagrams are not embedded; refer to the cited original source page.

> Classification is a best-fit study aid, not an official course mapping. **OUTSIDE** marks questions outside the specifically requested sections. Repeated questions from different sources are retained.

# TCP

## 5.2.1 End-to-End Issues (4 entries)

### Q1 — Midterm (2024)
*Source: Midterm (2024), page see source*

Q[1] What setting do Source and Destination end devices agree on during a
TCP connection establishment phase?

### Q2 — Midterm (2024)
*Source: Midterm (2024), page see source*

Q[2] In TCP connection management is connection establishment the
 only function it manages?

### Q5 — Midterm (2024)
*Source: Midterm (2024), page see source*

[5] Explain how can a TCP connection be fully utilized (keeping the pipe
full)?

### Prompt 9 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-TCP header: what parts do end devices agree on?

## 5.2.4 Sliding Window Revisited (1 entries)

### Q3 — Midterm (2024)
*Source: Midterm (2024), page see source*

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

## 5.2.5 Triggering Transmission (3 entries)

### QUESTION 9 — MCQ S-2024(1).pdf
*Source: MCQ S-2024(1).pdf, page 1–3*

QUESTION 9
    1. The TCP protocol running on a host was configured to immediately send
      any bytes received from an application to its destination. TCP will send
      the bytes to the destination even if they did not complete one MSS. This
        will cause the problem known as ______________________ to occur.
               I. Destination overwhelming.
              II. Nagle’s problem.
              III. Silly Window Syndrome.
           IV. Congestion.

### Q6 — Midterm (2024)
*Source: Midterm (2024), page see source*

[6] What is the relationship between Silly Window Syndrome and Nagle’s
Algorithm?

### Q7 — Midterm (2024)
*Source: Midterm (2024), page see source*

[7] Can a TCP-sender inform the TCP-receiver how to break the stream of
bytes into records? Explain your answer.

## 5.2.6 Adaptive Retransmission (4 entries)

### QUESTION 7 — MCQ S-2024(1).pdf
*Source: MCQ S-2024(1).pdf, page 1–3*

QUESTION 7
    1. TCP uses an adaptive retransmission mechanism to calculate
      the timeout value for a TCP connection’s timer. This mechanism takes
       into consideration an important factor which is______________________.
               I. Host congestion.
              II. variance in recorded round trip times.
              III. Estimated round trip time.
           IV. Destination buffer size.

### QUESTION 10 — MCQ S-2024(1).pdf
*Source: MCQ S-2024(1).pdf, page 1–3*

QUESTION 10
     1.  In calculating TCP timeout timers for adaptive retransmissions
      the sampleRTT measure is used. However, retransmission RTTs are not
      sampled because_____________________.
               I. Arriving acknowledgements are sampled randomly.
              II. Retransmitted segments do not get acknowledgements.
              III. Sampling all transmissions is an overhead.
           IV. Arriving acknowledgements are difficult to pair with the correct sent
        segment (original / copy) (i.e. you don’t know which segment it ACKs).

### Q2 — Midterm 2 (2024)
*Source: Midterm 2 (2024), page see source*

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

                                     1
                         Faculty of Computing and Information Technology
                              Department of Computer Science

                                         Fall 2024

### Q4 — Midterm (2024)
*Source: Midterm (2024), page see source*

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

                                        1
                           Faculty of Computing and Information Technology
                               Department of Computer Science

                  CS 701 Advanced Topics in Networking

                                              Fall 2024

  (b)    Is there a need to double the calculated timeout, explain your answer?

## 6.3 TCP Congestion Control (4 entries)

### Q11 — Midterm (2024)
*Source: Midterm (2024), page see source*

Q[11] Study the TCP trace in the figure below answer the following:

        11-1] Extract the time intervals representing slow start on startup, slow
        start after timeout.

        11-2] Explain what is going on from T = 0.5 to T = 1.9.

       11-3]At T = 2 what happened?

       11-4]Does this trace show fast retransmission and fast recovery?

                                               4
                            Faculty of Computing and Information Technology
                                Department of Computer Science

                   CS 701 Advanced Topics in Networking

                                               Fall 2024

### Prompt 11 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-Adaptive congestion control figure: trace algorithms and their actions.

### Prompt 14 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-Adaptive congestion control algorithm formula and final results.

### Prompt 15 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-Sign of congestion.

## 6.3.1 Additive Increase/Multiplicative Decrease (1 entries)

### Prompt 17 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-AIMD , decreased CW to the half.

## 6.3.2 Slow Start (2 entries)

### Q3 — Midterm 2 (2024)
*Source: Midterm 2 (2024), page see source*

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

                                     2
                         Faculty of Computing and Information Technology
                              Department of Computer Science

                                         Fall 2024

### Q8 — Midterm (2024)
*Source: Midterm (2024), page see source*

Q[8] Study the TCP protocol flow diagram shown in figure 1 below that
 represents the segment exchange between source “A” and destination
 “B”. Then complete the missing information in the scenario description
 sentences

                                      2
                         Faculty of Computing and Information Technology
                              Department of Computer Science

                 CS 701 Advanced Topics in Networking

                                            Fall 2024

Figure 1: An Active TCP Connection

                                     3
                                      Faculty of Computing and Information Technology
                                         Department of Computer Science

                         CS 701 Advanced Topics in Networking

                                                         Fall 2024

              8-1] Was the connection established successfully? Explain which
           segments are involved in the connection establishment phase.

slow start ,8-2]first Explainattempt?whereIf notallwhatdataproblemsegmentsoccurreddeliveredandsuccessfullyhow was it solved?from the
then put buffer size=1
             8-3] At the source host (A) what was the maximum window size
            reached? And why?

             8-4] Explain the Congestion control algorithm activated in the shown
            connection.

## 6.3.3 Fast Retransmit and Fast Recovery (0 entries)

# SDN

## 3.1 Software Stack (6 entries)

### Q1 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[1] Discuss one problem that SDN solved for network operators.  The computing industry was historically structured as a vertical market. This meant that a

### Q2 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[2] In the slides SDN was defined as “A network in which the control plane is physically separate from the forwarding plane, and a single control plane controls several forwarding devices.”, What does this definition imply? Explain your answer.

### Q3 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[3] What benefits did SDN gain from the transformation of the vertical mainframe?

### Q2 — واجب دفعتنا(1).pdf
*Source: واجب دفعتنا(1).pdf, page 2–5*

[Q2] Give one problem that SDN solved for network operators.

### Prompt 7 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-How 5G integrated with SDN , advantages, who benefited most.

### Prompt 10 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-SDN software stack figure: What is the component that responsible for control plane ? explain one of the roles of this component.

## 3.2 Bare-Metal Switch (0 entries)

## 3.3 Switch OS (0 entries)

## 3.4 Network OS (0 entries)

## 3.5 Leaf-Spine Fabric (1 entries)

### Q4 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[4] Explain what is the relation between SD-Fabric and leaf-spine fabric? Next briefly describe what is the role played by SD-Fabric in the SDN architecture?

# 5G

## 2.1 Overview (0 entries)

## 2.2 Radio Transmission (0 entries)

## 2.3 Radio Access Network (3 entries)

### Q5 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[5] In 5G cellular networks, the base station forwards both control and user plane packets between the Mobile Core and the UE. Does this include handover messages? Explain your answer.

### Q6 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[6] In the 5G mobile cellular networks architecture what is the backhaul network? What role does it play and is it part of the 3GPP standards?

### Q1 — واجب دفعتنا(1).pdf
*Source: واجب دفعتنا(1).pdf, page 2–5*

[Q1] In 5G cellular networks, the base station forwards both control and user

plane packets between the Mobile Core and the UE. Does this include handover

messages? Explain your answer.

## 2.4 Mobile Core (1 entries)

### Prompt 16 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-5GC , and functions of control plan.

## 5.1 Identity Management (2 entries)

### Q7 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[7] Referring to the 5G per-UE connection sequence discussed in the book, explain why does the secure control channel between the UE and the Core-CP 2 remains available? (See Figure 13 in the Web version of the book)

### Prompt 1 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

Referring to the 5G per-UE connection sequence discussed in the book, explain why does the secure control channel between the UE and the Core-CP 2 remains available? (See Figure 13 in the Web version of the book)

## 5.2 Functional Components (0 entries)

## 5.4 User Plane (0 entries)

# Edge Cloud

## 1.3 Cloud Technology (2 entries)

### Prompt 8 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-cloud platform: why we study it , two responsibilities of the components .

### Prompt 18 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

Key point in cloud is virtualization

## 1.3.1 Hardware Platform (1 entries)

### Q3 — واجب دفعتنا(1).pdf
*Source: واجب دفعتنا(1).pdf, page 2–5*

[Q3] How does the cloud components shown in the figure titled “An Overview of
a Cloud Computing System” in slide 11 map to the cloud components shown in
figure titled “ Cloud Technology - Hardware Platform” in slide 58 (see slides of
topic 7)?

## 1.3.2 Software Building Blocks (1 entries)

### Q9 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[9] Discuss what is the effect of disaggregation on cloud computing?

## 1.3.3 Switching Fabric (1 entries)

### Q8 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[8] Figure 1 shows the Server-routed networking scheme used in a data center network (DCN). Given the following path which two servers are communicating and where are they located? Next explain, how are the messages routed between the two servers.

## 2.1 Edge Cloud (2 entries)

### Q11 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[11] Compare between Cloud computing and Edge computing in terms of their architecture?

### Q4 — واجب دفعتنا(1).pdf
*Source: واجب دفعتنا(1).pdf, page 2–5*

[Q4] Compare between Cloud computing and Edge computing in terms of their
architecture?

## 2.2 Hybrid Cloud (2 entries)

### Q10 — مراجعة 2024(1).pdf
*Source: مراجعة 2024(1).pdf, page 1–4*

[10] Is a hybrid Cloud another instance of a hyperscale datacenter? Also, explain what is the role of an AMP in the hybrid cloud?

### Prompt 6 — الاختبار النهائي  بدون حل 2025(1).docx
*Source: الاختبار النهائي  بدون حل 2025(1).docx, page 1*

-Comparison between hybrid and hyper scale cloud.

# ⚠️ OUTSIDE — Questions beyond the specified sections

### QUESTION 1 — MCQ S-2024(1).pdf
**OUTSIDE specified topics** · Source: MCQ S-2024(1).pdf, page 1–3 · Suggested topic: other networking chapters

QUESTION 1
    1. A Student is watching a prerecorded lecture using his browser from a
      streaming website (e.g. Youtube). After watching the lecture for half an
      hour the browser must play the video frames stored in bytes 900K and
      up. However, his browser downloaded 890k bytes from the server. This
     means the students lecture_______________.
               I. Will continue to play until the student pauses the lecture.
              II. Will continue to play normally.
              III. Will be interrupted and the video will start from the beginning.
           IV. Will be interrupted and the video will freeze.

### QUESTION 2 — MCQ S-2024(1).pdf
**OUTSIDE specified topics** · Source: MCQ S-2024(1).pdf, page 1–3 · Suggested topic: other networking chapters

QUESTION 2
    1. The Internet is a packet switched network that applies the service
     model known as________________
               I.           Constant Bit Rate model.
              II.         Minimum 100 ms delay model.
              III.           Best Effort model.
           IV.           Real time model.

### QUESTION 3 — MCQ S-2024(1).pdf
**OUTSIDE specified topics** · Source: MCQ S-2024(1).pdf, page 1–3 · Suggested topic: other networking chapters

QUESTION 3
    1. Movies-R-US is a video streaming service that deploys a CDN network. A
     new movie is being offered to the clients of Movies-R-US which, many
       clients are waiting for its arrival. Thus, a large number of requests is
      expected to arrive at the service servers. This means Movies-R-US
       servers will______________________.
               I.  be overloaded by too many concurrent requests. However, they
         maintain good response time.
              II. redirect requests to different CDN companies.
              III. be overloaded by too many concurrent requests. Since a server has a
           finite number of resources (CPU, memory, disk bandwidth, etc.).
           IV. redirect requests to different server surrogates. Thus, maintaining
        good response time and throughput.

### QUESTION 4 — MCQ S-2024(1).pdf
**OUTSIDE specified topics** · Source: MCQ S-2024(1).pdf, page 1–3 · Suggested topic: other networking chapters

QUESTION 4
    1. Three Applications each running on a different host, Host (A), Host (B)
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
               I.  Specific port on Host (C) identified by 4-part address (Source IP and
         port# & Destination IP and port#).
              II. Specific port on Host (C) identified by 2-part address (Source port# &
         Destination port#).
              III. Port# = 4056 on Host (C).
           IV. Application on Host (C) can communicate only with one application at
         a time.

### QUESTION 5 — MCQ S-2024(1).pdf
**OUTSIDE specified topics** · Source: MCQ S-2024(1).pdf, page 1–3 · Suggested topic: other networking chapters

QUESTION 5
    1. The main difference between queuing disciplines FIFO and Fair Queuing
        is ______________.
               I. FIFO uses different queues for every packet flow passing through its
          router. While Fair queuing uses one queue for all flows.
              II. FIFO uses one queue for all packet flows passing through its router.
         While Fair queuing uses a different queue for each flow.
              III. FIFO uses a tail drop queue for all packet flows passing through its
          router. While Fair queuing uses one queue without tail drop.
           IV. FIFO uses only one priority queue for all packet flows passing through
            its router. While Fair queuing uses one weighted queue for packet
          flows.

### QUESTION 6 — MCQ S-2024(1).pdf
**OUTSIDE specified topics** · Source: MCQ S-2024(1).pdf, page 1–3 · Suggested topic: other networking chapters

QUESTION 6
    1. Consider a router that is managing three flows, on which packets of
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
               I.         From Flow A @ clock time 1.
              II.         From Flow B @ clock time 2.
              III.         From Flow A @ clock time 2.
           IV.         From Flow C @ clock time 1.

### QUESTION 8 — MCQ S-2024(1).pdf
**OUTSIDE specified topics** · Source: MCQ S-2024(1).pdf, page 1–3 · Suggested topic: other networking chapters

QUESTION 8
    1. A video conference application is considered a real time application
      because _____________________.
               I.  it has high congestion control requirements.
              II. it has high timing requirements on data delivery.
              III. it has high security requirements.
           IV. it has high reliability requirements on data delivery.

### Q4 — Midterm 2 (2024)
**OUTSIDE specified topics** · Source: Midterm 2 (2024), page see source · Suggested topic: other networking chapters

Q[4] A clothing company that has different branches in different cities has
implemented virtual private networks VPNs to allow their applications to make
their own forwarding decisions.
Briefly explain what mechanism VPNs implement to allow this feature and how
will the application messages be forwarded between end devices. [3 Marks]
[Note: You explanation should be one paragraph including important facts related to the
mechanism]

                                     3

### Q9 — Midterm (2024)
**OUTSIDE specified topics** · Source: Midterm (2024), page see source · Suggested topic: other networking chapters

Q[9] Compare between Queuing Disciplines FIFO and Fair Queuing?

### Q10 — Midterm (2024)
**OUTSIDE specified topics** · Source: Midterm (2024), page see source · Suggested topic: other networking chapters

Q[10] Two users, one using Telnet and one sending files with FTP, both
       send their traffic out via router R. The outbound link from R is slow
       enough that both users keep packets in R’s queue at all times. Discuss the
         relative performance seen by the Telnet user if R’s queuing policy for these
       two flows is:

         [Consider outbound traffic only. Assume Telnet packets have 1 byte of data, FTP packets
        have 512 bytes of data, and all packets have 40 bytes of headers.]
         (a) Round-robin service.
        (b) Fair queuing.

### Q12 — Midterm (2024)
**OUTSIDE specified topics** · Source: Midterm (2024), page see source · Suggested topic: other networking chapters

Q[12] Compare between the two protocols RTP and UDP. Use the following
criteria. The criteria list: Type of application served, Does it perform the
demultiplexing service, finally explain if it uses sequence numbers and
why.

[Note: Do not include the RTCP protocol in the comparison]

                                       5

# Source files

- واجب دفعتنا(1).pdf
- مراجعة 2024(1).pdf
- MCQ S-2024(1).pdf
- اسئلة الميد 2(1).pdf
- أسئلة الميد(1).pdf
- الاختبار النهائي  بدون حل 2025(1).docx