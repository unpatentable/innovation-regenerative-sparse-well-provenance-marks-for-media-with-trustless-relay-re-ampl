# Regenerative Sparse-Well Provenance Marks for Media with Trustless Relay Re-Amplification

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Arts Technologies](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=arts-technologies)

---

### Why We Invented This Technology
Root constraint: there is no proof of origin for a photo, video or voice clip that stays attached once the file is shared. Signed provenance metadata (C2PA Content Credentials) is dropped by re-encoding on the largest social and messaging services and by screenshots, and a signed photo of a screen showing a fake still validates. The several billion people who see media through those apps therefore cannot tell camera-captured from synthetic, and the harm falls hardest on families and elderly people hit by voice-clone scams, on women and teenagers targeted with fake intimate images, and on witnesses whose real footage is dismissed as fake. I did not verify a loss figure, and if nothing changes these harms grow as generation gets cheaper. It stays unsolved because it cuts across camera makers, codecs, platforms and messaging apps, no single party profits from fixing it, and pixel-layer watermarks are proprietary and still leave gaps.

### The Innovation
## Abstract
Capture-time provenance marks fade with every re-encode, crop and re-film, and existing schemes keep the embedder secret, so only the originator can restore them. This concept inverts that assumption. A fully public sparse embedding code carries a self-certifying payload: an implicit certificate plus a message-recovery signature whose recovered message is a sparse-support sketch of the scene. Forgery is blocked by the signature and sketch, not by embedder secrecy. Any phone, messenger or screenshot service can therefore verify offline and re-amplify the fading mark without keys or trust. Readout borrows digital-assay practice: partitioned wells, presence/absence decoding, control wells and a dilution ladder. Provenance strengthens as media travels.

## Background & Prior Work
C2PA Content Credentials sign metadata that platforms strip. "Durable" credentials recover it through watermark or fingerprint lookup in a manifest repository, which is a registry dependency. Self-contained signed watermarks are already published:
- README embeds a signature over a pHash in a roughly 4,096-bit deep watermark (https://arxiv.org/abs/2507.04495).
- MetaSeal embeds a signature over semantic features (https://arxiv.org/html/2509.10766v1).
- Fairoze et al. analyse how hard robust, publicly detectable watermarks are to build (https://arxiv.org/pdf/2502.04901).

The claim here is therefore narrowed: embedding a signed robust hash is not new. In all located work embedding remains a signer-side act. Asymmetric Phase Coding states that the verification key carries no ability to embed (https://arxiv.org/pdf/2608.29212). InvisMark treats a public encoder as a forgery risk (https://arxiv.org/pdf/2411.07795). No located work lets an untrusted intermediary restore a decaying mark, and none verifies by projecting received content onto a signed sparse support with channel-calibrated thresholds.

## Competitive Landscape & Strategic Edge
The main players are Adobe/C2PA (TrustMark), Google (SynthID), Digimarc, Meta (VideoSeal), Truepic, and Sony/Leica/Nikon signing cameras. All treat robustness as a one-shot property fixed at embedding, and most keep detectors or embedders proprietary. The blind spot is that provenance is a positive claim. Removing a mark only downgrades media to "unproven", so embedder secrecy buys nothing once a signature binds the payload to content. Dropping secrecy unlocks network-effect robustness: every compliant hop acts as a regenerative repeater. A CVPR 2026 workshop paper documents watermark/manifest desynchronisation in dual-infrastructure designs (Nemecek, "Authenticated Contradictions"). A single self-certifying in-band payload avoids that failure, and the fully open codebook suits public-domain publication.

## Core Concept
**1. Canonical frame and wells (digital-assay partitioning).** Luminance is defined on a canonical lattice with a 1,024-pixel long side, partitioned into 32×32-pixel wells (768 wells at 4:3). Each data well receives exactly one of M = 32 public atoms, giving 5 bits by presence/absence, which is a sparse superposition code with one active column per section. Atoms are DCT-II basis functions with radial frequency of 2–4 cycles per well (0.0625–0.125 cycles/pixel), chosen to survive 2× downscaling and JPEG. Amplitude is JND-shaped at about 2 grey levels RMS, roughly 42 dB PSNR (calculated). Embedding is informed: the embedder subtracts the host's projection onto the 32 atoms so the intended atom wins by a fixed margin. Readout is argmax matched-filter energy. Wells with a top-1/top-2 energy ratio below 1.5 are discarded as erasures, like invalid partitions in digital PCR.

**2. Control wells and dilution ladder.** One well in sixteen is a control well using four reserved atoms. Control symbols follow a two-dimensional de Bruijn-type perfect map, so any 3×3 window of control wells fixes absolute lattice position. The 128-pixel periodicity gives autocorrelation peaks for homography estimation, with a required registration error of ≤1 canonical pixel. Controls are embedded at three amplitude rungs (1×, 0.5×, 0.25×). The surviving rungs give a local attenuation estimate c, acting as an internal standard. The verifier reports one of three states:
- **Unproven:** no controls found.
- **Inconclusive:** controls present but payload undecodable; the user should obtain a better copy.
- **Decoded:** a per-region verdict map is shown.

Missing controls beside intact neighbours localise edits.

**3. Self-certifying payload (per-device profile, 1,064 bits).**
- 64-bit header: version, issuer index, validity epoch, assurance level, media type, aspect code, capture minute.
- 264-bit ECQV implicit certificate on secp256r1. The verifier reconstructs the device key as Q = H(cert)·P + Q_issuer using a cached issuer-root list (kilobytes, shipped like TLS roots).
- ECPVS message-recovery signature: a 256-bit s, plus a recoverable part holding a 432-bit sketch and 48 bits of redundancy.
- Compact profile (576 bits): a 16-bit batch-key identifier replaces the certificate, and the sketch shrinks to 192 bits.

The payload is RaptorQ-encoded (RFC 6330). The symbol identifier is the lattice coordinate (plus frame phase for video), so any crop yields distinct symbols. The coarse layer offers 720 data wells × 5 bits = 3,600 raw bits, rate 0.30. Decoding needs about 224 clean wells. With 20% erasures, that is a crop retaining about 40% of the frame for the full profile, or about 21% for the compact profile (calculated estimates). An optional fine layer at 2,048-pixel scale extends crop tolerance when resolution survives.

**4. Sparse-support sketch and projection verification.** The frame is divided into 4×3 regions. Each is mean-removed, contrast-normalised and resampled to 8×8 (64 dimensions). Orthogonal matching pursuit over a frozen public 128-atom dictionary (K-SVD-trained, published) selects K = 3 atoms. The signed data per region are three 7-bit indices plus a 3-bit quantised captured-energy fraction ρ0 (24 bits; 288 bits total). Two foveal regions add 72 bits each, placed by a standard face/text detector: a 24-bit box, six atom indices, and ρ0.

The verifier never recomputes a hash, which avoids the known instability of atom selection under distortion. It projects the received region x′ onto the signed support S and computes ρ′ = ‖P_S x′‖² / ‖x′‖². A region passes if ρ′ ≥ ρ0 − Δ(c), where Δ is the tolerance tabulated against ladder attenuation c. An unrelated region captures about K/64 ≈ 5% of energy on a random support (estimate under whitening), giving wide separation. The recovered sketch is also rendered as a ghost thumbnail for human comparison.

**5. Trustless regeneration (the central mechanism).** Because atoms, lattice and coding are public, any relay can restore the mark. Relays include gallery apps, messenger clients, OS screenshot services, and a phone re-filming a screen. The steps are:
1. Estimate homography H from the controls.
2. Decode and verify the signature offline.
3. Run the projection test.
4. For each passing well, measure the surviving amplitude â of the decoded atom and add (a* − â)·atom, warped by H⁻¹ and JND-limited, into the current pixel grid.

Marks stay on the original lattice, so regeneration is idempotent, converges to nominal amplitude a*, and accumulates no drift. A malicious relay gains nothing: transplanting the payload onto other content fails the projection test, and altering the payload fails the signature. Regenerating relays skip regions that fail.

**6. Video and audio.** For video, each frame carries different RaptorQ symbols with a frame phase in the control wells. A sketch is signed per 2-second segment, and verifiers accumulate wells across frames, which supports re-filmed playback. For audio, wells are 256 ms time-frequency tiles with 1-of-16 chirplet atoms, placed under a psychoacoustic masking threshold in 0.6–3.2 kHz sub-bands. The raw rate is roughly 30–60 bit/s (estimate), and the sketch is the sparse support of the mel-band envelope. The compact payload needs tens of seconds, which limits use on short calls.

## Physics & Logical Feasibility
Matched filtering over 1,024 pixels gives a processing gain of √1024 = 32. With a 2-level mark and an assumed 5-level in-band codec noise, correlation SNR is about 12.8 (22 dB). That exceeds the roughly 10–12 dB that 32-ary orthogonal detection needs for percent-level symbol error (textbook estimate, to be measured). Informed embedding removes host interference at embedding. Per-frame verification costs about 768 × 36 × 1,024 ≈ 28 million multiply-adds plus one FFT and a few elliptic-curve operations, which is trivial for low-end phones. Regeneration creates no information: it re-synthesises a publicly decodable signal, bounded by JND masking.

Critical assumptions:
- Registration within one canonical pixel.
- Platform downscaling of no more than about 2× from canonical for the coarse layer.
- Signing inside a trusted execution environment fed by the sensor pipeline.

Still-image survival through screen re-filming is the least certain claim. Video accumulation mitigates it.

## Implementation Readiness & Key Constraints
All parts exist: TrustZone or Secure Enclave trusted applications, ECQV (SEC 4), ECPVS (ANSI X9.92), RaptorQ, DCT atoms, K-SVD dictionaries, and WebAssembly verifiers.

Roadmap:
1. Months 0–6: reference embedder/verifier and open test vectors. Measure symbol-error curves under JPEG, WebP, H.264, AV1, scaling and screen-camera capture.
2. Months 6–12: freeze dictionary and lattice. Ship a PWA verifier and a camera SDK with an assurance-level flag (hardware-backed versus software keys).
3. Months 12–24: relay SDKs for messengers and galleries. Map the payload as a C2PA soft binding.

Constraints: mainstream hardware keystores expose ECDSA or Ed25519, not ECQV/ECPVS, so top assurance needs OEM trusted applications. Certificates renew periodically online at the capture device; verifiers stay offline. Estimated development cost is $4–6M, within the ceiling.

## Utility & Purpose
The scheme gives authentic photos, video and audio a proof of origin that survives stripping, recompression, cropping and forwarding. Anyone can check it offline on an inexpensive phone, including by pointing the camera at another screen. Beneficiaries include citizen journalists whose footage is dismissed as fake, courts and insurers assessing phone evidence, creators seeking attribution or AI-training compensation, and platforms that must label content. The three-state readout prevents "no mark" being misread as "fake". The verdict map and ghost thumbnail show where a genuine capture was altered, which bears directly on deepfake intimate imagery and manipulated crisis footage.

## Potential Applications & Impact
Near-term uses:
- Messenger "verified capture" badges that persist through forwarding.
- Newsroom intake triage.
- Insurance-claim photo validation.
- Body-camera and dash-camera evidence chains.
- Creator attribution that survives reposting.
- Rolling in-band call authentication (longer calls only).

Longer-term, regeneration turns provenance from a decaying asset into one maintained by the network, much as regenerative repeaters enabled long-haul digital links. The open codebook lets browsers, operating systems and cameras interoperate without licensing. Projection-onto-signed-support verification could carry over to document scanning and medical-image integrity. The control-well and dilution-ladder convention offers watermarking a principled "inconclusive" state and channel-calibrated thresholds, borrowed from quantitative assay design.

## Market/Adoption Feasibility (If Applicable)
Adoption needs no new hardware, registry or per-verification fee. Costs are software integration and issuer operations comparable to a small certificate authority. Drivers include EU AI Act transparency obligations, platform provenance commitments, and existing C2PA deployments that the payload can complement as a soft binding. The first partial deployment already works, because one capture app plus one web verifier is enough. Each additional relay adds robustness, an incentive closed schemes lack. Barriers are OEM cooperation for hardware-backed signing, standardisation of the dictionary and lattice, and creator tolerance of a 42 dB mark.

## Risk & Counterarguments
- **Sketch collisions.** Low-bit sketches miss subtle identity-preserving edits. Foveal regions help but do not close the gap; fine edits need the fine layer or a C2PA hard binding.
- **Removal.** Diffusion regeneration strips the mark and yields "unproven"; users must not read that as proof of fakery.
- **Analog hole.** Re-filming a fabricated screen with a signing camera remains a capture-side problem, mitigated by depth or parallax attestation outside this scope.
- **Key extraction.** Extraction from weak devices is bounded by assurance flags and short validity epochs.
- **Privacy.** Device-linked keys risk tracking; the batch-key profile and rotating certificates reduce it.
- **Capacity.** Telephony audio capacity may prove too low.

## Open Questions & Future Research Directions
- Measured symbol-error and crop-survival curves across real platform pipelines and screen-camera geometries.
- Optimal atom bands and well sizes per layer.
- Learned dictionaries versus fixed ones for sketch discrimination, including adversarial collision search against the projection test.
- Tabulating Δ(c) from ladder statistics.
- Regeneration stability over many hops with mixed implementations.
- Nested co-signatures recording relay generations.
- Post-quantum signatures, whose size currently exceeds payload capacity.
- Low-rate voice-codec carriers for calls.
- A witness-sensor liveness option (gyroscope versus global motion, bone-conduction pickup versus microphone) to close the capture-side analog hole.
- Standardisation through C2PA and IETF.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is README (https://arxiv.org/abs/2507.04495), MetaSeal (https://arxiv.org/html/2509.10766v1) and Fairoze et al. (https://arxiv.org/pdf/2502.04901). These already embed signatures over robust hashes for registry-free public verification, so that element is not claimed. Three things are new relative to them:
- A deliberately public, keyless embedder on a fixed lattice that lets untrusted relays idempotently re-amplify a verified mark. Located prior art treats this capability as absent or dangerous.
- Verification by projection onto a signed sparse support, with thresholds calibrated by a co-embedded dilution ladder.
- Control-well three-state readout combined with a message-recovery signature and implicit-certificate payload.

Sparse-domain watermarking and Digimarc's sparse modulation differ in purpose and mechanism.

## References & Prior Art Checks
- README: https://arxiv.org/abs/2507.04495
- MetaSeal: https://arxiv.org/html/2509.10766v1
- Fairoze et al.: https://arxiv.org/pdf/2502.04901
- Asymmetric Phase Coding: https://arxiv.org/pdf/2608.29212
- InvisMark: https://arxiv.org/pdf/2411.07795
- Nemecek, CVPRW 2026: https://openaccess.thecvf.com/content/CVPR2026W/APAI/papers/Nemecek_Authenticated_Contradictions_from_Desynchronized_Provenance_and_Watermarking_CVPRW_2026_paper.pdf
- Digimarc US 10432818: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10432818
- Distortion-resistant sparse-coding fingerprinting: https://www.researchgate.net/publication/321329421_Robust_Image_Fingerprinting_via_Distortion-Resistant_Sparse_Coding
- From recall: C2PA specification; Joseph & Barron, sparse superposition codes; SEC 4 (ECQV); ANSI X9.92 (ECPVS); RFC 6330; StegaStamp (Tancik et al.).

**Prior art searched:**
1. "robust watermark carrying embedded digital signature and perceptual hash, offline self-contained provenance verification without manifest repository". Used: README, Fairoze et al., MetaSeal.
2. "watermark regeneration re-embedding by intermediary after public verification, publicly embeddable watermark refresh survives re-encoding provenance". Used: Asymmetric Phase Coding, InvisMark, Authenticated Contradictions. No relay-regeneration result was found.
3. "sparse superposition code image watermark dictionary atom position modulation signed sparse sketch authentication screen-camera robust". Used: Digimarc sparse modulation, distortion-resistant sparse-coding fingerprinting. No full match was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/regenerative-sparse-well-provenance-marks-for-media-with-trustless-relay-re-amplification)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-regenerative-sparse-well-provenance-marks-for-media-with-trustless-relay-re-amplification)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-regenerative-sparse-well-provenance-marks-for-media-with-trustless-relay-re-amplification)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Regenerative-Sparse-Well-Provenance-Marks-for-Media-with-Trustless-Relay-Re-Amplification.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Regenerative-Sparse-Well-Provenance-Marks-for-Media-with-Trustless-Rel.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Regenerative-Sparse-Well-Provenance-Marks-for-Media-with-Trustless-R.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/oJhmRYNOQilCJXTAdPYUcltbm3BHmIZgzHNs1BvcjjY)
- [View Implementation Guide on Arweave](https://arweave.net/kQgy5z2y3alzT4NJM1PuaZqRhpxSDKWpb1QXcZn93MM)

**Suggested Citation:**
> Unpatentable.org (2026). *Regenerative Sparse-Well Provenance Marks for Media with Trustless Relay Re-Amplification.* Defensive Publication Series.
> https://unpatentable.org/innovation/regenerative-sparse-well-provenance-marks-for-media-with-trustless-relay-re-amplification

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Arts Technologies",
  "published": "2026-12-13",
  "arweave_main_tx": "oJhmRYNOQilCJXTAdPYUcltbm3BHmIZgzHNs1BvcjjY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "kQgy5z2y3alzT4NJM1PuaZqRhpxSDKWpb1QXcZn93MM",
  "value_unlocked": "$68B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
