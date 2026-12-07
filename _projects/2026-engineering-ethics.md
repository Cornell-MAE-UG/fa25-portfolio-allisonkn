---
layout: project
title: "What Does It Take to Call a Design Safe?"
description: "An engineering ethics reflection on the Boeing 737 MAX, public safety, and the evidence behind design decisions."
permalink: /projects/2026-engineering-ethics/
---
# What Does It Take to Call a Design Safe?

When I first worked through the Boeing 737 MAX case, one of my questions was whether the aircraft’s handling system should have been explicitly described in the pilot manual. That seemed like a question about documentation. Across Weeks 7–9, I came to see it as a question about the design itself. If engineers rely on pilots to recognize and respond to a failure, then what pilots know, what warnings they receive, and how much time they have to react are all part of the system’s safety. The case changed what I think an engineer should be prepared to explain before calling a design safe.

## When a Design Depends on the Pilot

The original Maneuvering Characteristics Augmentation System, or MCAS, could use a reading from a single angle-of-attack sensor to command nose-down stabilizer trim. An erroneous reading could lead to repeated commands. [1, 2] In my Week 7 worksheet, I questioned whether saving airlines training time justified leaving MCAS out of the pilot manual. The more I thought about it, the more I saw how the training decision depended on a technical assumption. If the flight crew was expected to recover from an erroneous activation, engineers needed evidence that pilots could recognize what was happening and respond under realistic conditions. The NTSB found that the crews’ responses to unintended MCAS operation differed from the assumptions used in the safety assessment. [1] Boeing and the airlines stood to benefit from limiting retraining, while pilots and passengers would bear the consequences if that assumption proved wrong. [2] Passengers had virtually no way to assess the risk they were taking. (*Week 7 Activity Worksheet*, pp. 1–3, and *Week 8 Activity Worksheet*, p. 1.)

## Evidence and Assumptions

Week 8 made me more careful about what I could infer from the available evidence. In my worksheet, I asked how much the FAA knew about MCAS during certification and what testing had been done on the interaction between the sensor and the software. The single-sensor dependency explains how one erroneous input could affect the aircraft. It leaves open what specific individuals knew or which alternatives they considered. The worksheet describes a more specific finding from the congressional investigation. Boeing engineers discussed the possibility that repeated MCAS activations could leave pilots fighting the system, and certification validation did not test those repeated activations. [2] That gap sharpened my ethical judgment. Once a plausible failure scenario had been raised, it warranted a test that could show whether the crew could manage it. (*Week 8 Activity Worksheet*, pp. 1, 5.)

## Documentation, Redundancy, and Responsibility

In Week 9, I looked at how the meaning of words like *documentation* and *redundancy* changes depending on who is using them. For a manufacturer, the scope of a manual update might depend on whether a change is classified as major. For a pilot, its importance depends on whether that information helps diagnose and respond to an unfamiliar problem in flight. I also found it useful to ask what a second sensor actually does during a failure. If the control logic can act on one erroneous reading, the presence of another sensor tells me very little about how the aircraft will behave. In both cases, I found that defining the term in terms of what someone actually needs the system to do made the ethical question easier to answer. (*Week 9 Activity Worksheet*, pp. 1–2.)

The ASME Code of Ethics helped me think through what an engineer should do when those questions remain unresolved. Canon 4 recognizes a duty to serve an employer faithfully and avoid conflicts of interest. Canon 1 gives priority to the safety, health, and welfare of the public. [3] Cost and schedule can shape the options a team considers. An engineer should be willing to withhold approval when the evidence leaves a serious safety question unresolved. That responsibility also belongs to the organization. A team needs a way to record a concern, give someone the authority to investigate it, and make sure it stays open until there is evidence to resolve it. Otherwise, a concern raised in one meeting can disappear before the people responsible for approval ever see it. (*Week 9 Activity Worksheet*, pp. 5–7.)

## Applying the Lesson to CUAir

I can apply that lesson to my own work on CUAir’s tilt-rotor system. After a crash in which bracket deformation allowed the gears to disengage, I redesigned the assembly and used ground tests to check whether the gears stayed engaged during fast transitions at full thrust. The case gives me a more precise way to describe that result. I can say that the redesigned gears stayed engaged during the ground test at full thrust and a tilt rate of 180 degrees per second. If the team wants to use that result to make a flight decision, I should also explain which aircraft motions and combined loads the test represented. The person making that decision needs those details as much as they need the test outcome.

The question I want to bring into future design reviews is simple. If this assumption turns out to be wrong, who will have to respond, and what will they know at that moment? The answer can change which failure I test, what I put in a report, or whether I am ready to sign off. It also makes the obligation to protect public safety concrete enough to guide a decision while there is still time to change the design.

## References

1. National Transportation Safety Board. [*Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*](https://www.ntsb.gov/investigations/AccidentReports/Reports/ASR1901.pdf). Safety Recommendation Report ASR-19-01, 2019.
2. U.S. House Committee on Transportation and Infrastructure. [*The Design, Development & Certification of the Boeing 737 MAX*](https://democrats-transportation.house.gov/imo/media/doc/2020.09.15%20FINAL%20737%20MAX%20Report%20for%20Public%20Release.pdf). Final Committee Report, 2020.
3. ASME. [*Code of Ethics of Engineers*](https://www.asme.org/getmedia/3e165b2b-f7e7-4106-a772-5f0586d2268e/p-15-7-ethics.pdf). Society Policy P-15.7, October 2021.

### Course materials

- *Week 7 Activity Worksheet*. Cornell University course materials.
- *Week 8 Activity Worksheet*. Cornell University course materials.
- *Week 9 Activity Worksheet*. Cornell University course materials.

[← Back to Projects]({{ '/projects/' | relative_url }})
