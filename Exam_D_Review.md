# Post Exam:
- STP Toolkit :
  - BPDU (Bridge protocol Data Unit) Guard(Protects the Edge): :
    - ***Internet***This feature stops any switch or unauthorized device from connecting to a user-facing port [1].
      How it works: If an interface receives any BPDU frame, the switch assumes someone plugged in an unauthorized switch or a hacker is running a tool [1].
      It immediately shuts down the port to prevent loops [1].
    - Self: BPDU Guard is applied towrds end devices, and turnes to err-disabled mode if it recives ANY BPDU's   
  - Root Guard:
    - Root Guard is applied within the network backbone (directed downstream away from the core devices towards the distribution). This feature goes into err-disbaled mode
      if the interface receives suprior bpdu's.
