# Q-Day Clock
### Science, risk and the imagination of the unknown

**A symbolic six-level clock to make quantum risk readable.**

![Q-Day Clock: science, risk and the imagination of the unknown](1-capa-qday.png)

**Author: Fábio Henrique**  
v2.4 base · Presentation of 11/02/2026 · No new scientific review

[PDF presentation](3-Q-Day-Clock-Apresentacao-ea3f2fc8.pdf) · [Quick read](5-Q-Day-Clock-Apresentacao-Independente-v2.4-Fabio-Henrique-0b7704a9.txt) · [Study](1-Q-Day-Clock-v2.4-Estudo-Fabio-11c09760.docx) · [Technical matrix](2-Q-Day-Clock-v2.4-Matriz-Fabio-7d00f8d7.xlsx)

> **The risk doesn't start at midnight.** Data encrypted today can be collected for a future decryption attempt. Preparing the migration doesn't depend on knowing the date of Q-Day.

## An instrument facing the unknown

The Q-Day Clock is a conceptual proposal to communicate the advance of quantum computing and its relationship with the risk to cryptography. The scale runs from Genesis, at 5:00, to Q-Day, at 0:00. It is inspired by the Kardashev Scale and the Doomsday Clock, with no official tie to those references.

The minutes are **symbolic positions**. They do not represent remaining time, probability of attack or percentage of progress. The project serves education and security planning: it is not a technical standard, a certification or a recognized forecast.

## Base position: 3:00, provisional

**Level 3 - Stability.** v2.4 keeps this position because of qualitative advances in error correction, but records a gap: the combined requirement inherited from Level 2 still lacks independent proof and validation. At least 500 physical qubits and below-threshold error suppression must appear **in the same processor**. Adding qualities from different machines is not valid.

A strict application of the criteria admits **4:00**, at the exit of Level 2. Therefore, 3:00 is not a consolidated position nor a scientific update performed on the date of this presentation.

## The six levels

![Conceptual scale of the Q-Day Clock, from 5:00 to 0:00](2-escala-qday.png)

| Level | Position | What changes |
| :--- | :--- | :--- |
| **1 · Genesis** | 5:00 | Initial control of physical qubits, high noise and demonstration circuits. |
| **2 · Advantage** | 4:00 | Specific tasks and the first protection advances. Requires ≥500 physical qubits and below-threshold suppression in the same processor. |
| **3 · Stability** | 3:00 | Protected logical information and error correction in short windows. Provisional position of v2.4. |
| **4 · Scalability** | 2:00 | Hundreds to thousands of logical qubits, continuous fault tolerance and reproducible scientific utility. Does not require breaking RSA-2048. |
| **5 · Critical Proximity** | 1:00 | First break of RSA-2048 or ECC-256 by Shor on fault-tolerant hardware, verified by third parties and executed in days. |
| **6 · Q-Day** | 0:00 | Repeatable and economically rational cryptanalysis: two independent targets broken, published cost and execution in hours. |

The table summarizes the method. The full requirements, rates and caveats are in the study and the matrix.

## What makes the hand move

The assessment combines logical qubits, error correction, fidelity, operations, resources, and attack time and cost. **Physical qubits do not automatically convert into logical qubits.**

Advancing requires every indicator of the tier, peer-reviewed evidence or independent reproduction, and at least two independent groups. Announcements and roadmaps are not enough. The provisional position is a declared exception, not a general waiver of criteria.

Refutation of evidence and mitigation, such as post-quantum migration, can justify moving back. Moving back does not erase past exposure: protecting future traffic does not remove copies already captured.

## Prepare before you need to

Shor threatens RSA and elliptic curves, not all of cryptography. AES-256 has a different threat model, with no absolute guarantee. The "harvest now, decrypt later" risk demands special attention to data that must remain secret for many years.

- **Inventory** algorithms, certificates, keys, libraries and dependencies.
- **Prioritize** long-secrecy data and systems whose replacement is slow.
- **Test the post-quantum migration**, with interoperability, performance and governance.
- **Keep crypto-agility** and follow the evidence, not just the headlines.

The base highlights ML-KEM, ML-DSA and SLH-DSA. The clock communicates risk; it does not replace security engineering nor each organization's own assessment.

## Scenarios are not predictions

The v2.4 windows are the union of the accelerated, moderate and conservative scenarios. They are not statistical intervals or calculated probabilities.

| Milestone | Union of the v2.4 scenarios |
| :--- | :--- |
| Level 4 | 2027–2033 |
| Level 5 | 2030–2036 |
| Q-Day in the scenarios | 2032–2038 |

**Entry into Level 6 still has no fixed date.** A milestone is only reached when its conditions are demonstrated. No animation, visual choice or headline moves the hand.

## Mystery without confusing fiction with evidence

![Original illustrative art of the clock](3-relogio-original.png)

*Speculative art recovered from the PDF presentation. The illustrated dial is not a technical diagram nor does it indicate the current position.*

Mystery, cosmic horror and scientific fascination run through the project. Lovecraft, the Necronomicon and Nostradamus are artistic references, never proofs, prophecies or evidence of supernatural phenomena.

The future experience proposes exploring the six levels with explanations, criteria, impact and an atmosphere of their own, distinguishing the visited level from the current position. **It is a proposal, not an already implemented experience.** Time, criteria and status must remain accessible, without depending only on color, movement or sound.

The content distinguishes four registers: **Demonstrated**, **Projection**, **Conceptual** and **Speculative**. Visual force does not change the weight of the evidence.

## Files to read, check and download

| File | Use |
| :--- | :--- |
| [Study v2.4 · DOCX](1-Q-Day-Clock-v2.4-Estudo-Fabio-11c09760.docx) | Method, criteria, discussion and sources. |
| [Technical matrix v2.4 · XLSX](2-Q-Day-Clock-v2.4-Matriz-Fabio-7d00f8d7.xlsx) | Indicators, data, formulas and the base scenarios. |
| [Full presentation · PDF](3-Q-Day-Clock-Apresentacao-ea3f2fc8.pdf) | Visual explanation in eight pages. |
| [Full presentation · TXT](4-Q-Day-Clock-Apresentacao-cfa098b8.txt) | Explanatory content in portable format. |
| [Short standalone presentation · TXT](5-Q-Day-Clock-Apresentacao-Independente-v2.4-Fabio-Henrique-0b7704a9.txt) | Quick read, forwarding and use as context. |

Open the file to use GitHub's download option. The **Code → Download ZIP** menu downloads the full repository. The current files preserve the Fábio Henrique authorship. Replaced summaries are not part of this collection.

## Sources and limits

This presentation derives from the v2.4 base documents, without independently updating their sources. For the method, see especially sections 2.1 and 6.1–6.4 of the study.

Selected references from the base: [Shor](https://doi.org/10.1137/S0097539795293172), [below-threshold correction](https://doi.org/10.1038/s41586-024-08449-y), [Mosca](https://doi.org/10.1109/MSP.2018.3761723), [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203), [FIPS 204](https://doi.org/10.6028/NIST.FIPS.204) and [FIPS 205](https://doi.org/10.6028/NIST.FIPS.205).

No official affiliation with the cited institutions. Public availability for consultation and download does not grant a reuse license.
