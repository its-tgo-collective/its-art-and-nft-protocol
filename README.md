# ITS Art & NFT Protocol

**True Digital Ownership for Artists and Creators**

[![Version DOI](https://img.shields.io/badge/Version%20DOI-10.5281%2Fzenodo.25455347-blue)](https://doi.org/10.5281/zenodo.25455347)
[![Concept DOI](https://img.shields.io/badge/Concept%20DOI-10.5281%2Fzenodo.24093654-lightgrey)](https://doi.org/10.5281/zenodo.24093654)

Status: Release v1.2.0  
License for Concept Text: CC0 1.0 Universal (Public Domain)  
License for Protected Works / Specifications: ITS Public License v1.2.0 (see LICENSE.md)

## The Problem with current NFTs

Current NFTs are fundamentally broken. They are merely links to external servers (often centralized).

- The artwork itself is not on the blockchain.
- Anyone can copy the image and use it for AI training.
- If the server goes down, the NFT becomes an empty token.
- The artist loses control over their creation.

## The Solution: The ITS Art Protocol

The ITS (Individual Tech Seal) revolutionizes digital art by creating an **encrypted, on-chain artifact**. When an artist mints an ITS-NFT, the artwork itself is encrypted using the artist's Biography Fragment (a unique cryptographic key) and stored directly on the blockchain.

- **True Scarcity:** Only the owner of the NFT holds the decryption key (View Key). The artwork cannot be copied or viewed by unauthorized parties.
- **Anti-AI Protection:** AI scrapers see only encrypted data (cryptographic noise). The Z6 Hardware Vector blocks any attempt to process the image without the key.
- **Forensic Theft Tracing:** If someone attempts to steal the key or brute-force the encryption, the Z6 Vector triggers a lockdown and logs the attacker's hardware ID on the Storage Chain.

## How it works

1. **Minting:** The artist encrypts the work with their Biography Fragment. The encrypted payload is uploaded to the Storage Chain.
2. **Ownership Transfer:** When the NFT is sold, a unique `View Key` is transferred to the buyer, allowing them to decrypt and view the artwork.
3. **Provenance:** Every view, transfer, and attempted theft is permanently logged in the ITS Audit Trail.
4. **Provenance & Usage Markers:** Exports and derivatives can carry a
   signed ProvenanceToken and UsageMarker (see
   `../individual-tech-seal-and-framework/prototypes/seal-provenance-token/`).
   The standalone prototype produces PQC-encrypted logs and a Merkle root
   that can later be anchored on the Storage Chain via NFO.

## Creative Sanctuaries (Physical Privacy)

Digital art is not the only thing that needs protection. In the 6G era, physical workspaces, exhibitions, and performances can be sensed, tracked, and analyzed by unauthorized networks.

Physical artists can declare their workspaces as "Do-Not-Sense Zones" using the [Do-Not-Sense Mesh](https://github.com/its-tgo-collective/do-not-sense-mesh) (Concept DOI: 10.5281/zenodo.24660460). By utilizing the TGO's "Creative Sanctuary Certificates", artists can ensure their physical privacy is protected during the creative process, mirroring the digital protection of their `.seal`-encrypted artworks.

## Ecosystem Integration

This protocol is not a standalone tool. It is the application layer for a broader ecosystem:

- [ITS Framework](https://github.com/its-tgo-collective/individual-tech-seal-and-framework) (Concept DOI: 10.5281/zenodo.24055640): Provides the cryptographic Aura and the hardware-enforced Z6 Vector that protect the artwork.
- [TGO Framework](https://github.com/its-tgo-collective/tech-governance-organization) (Concept DOI: 10.5281/zenodo.24056813): Acts as the institutional guardian that enforces the rules, manages the Authorized Sensing Registry, and issues "Creative Sanctuary Certificates".
- [Do-Not-Sense Mesh](https://github.com/its-tgo-collective/do-not-sense-mesh) (Concept DOI: 10.5281/zenodo.24660460): Provides physical privacy against unauthorized 6G ISAC sensing.
- [Neutral Federated Oracle (NFO)](https://github.com/its-tgo-collective/neutral-federated-oracle) (Concept DOI: 10.5281/zenodo.24698749): Provides decentralized AI validation and usage attestation.

This is not just a speculative link. It is the artwork itself, protected in both the digital and physical realms.

## License

- Concept and philosophical texts (e.g. MANIFESTO.md, ECOSYSTEM_MAP.md): CC0-1.0
- Specifications, reference implementations, contracts, .seal and Z6 definitions: ITS Public License v1.2.0 (see LICENSE.md)
- Names "ITS", "TGO", "Aura", "Z6": trademarks of The ITS Collective; no trademark license granted

See NOTICE.md for licensor identification, Core Intent, and contract addresses.

## Resources

- ITS Art & NFT Protocol v1.2.0 (Version DOI): [10.5281/zenodo.25455347](https://doi.org/10.5281/zenodo.25455347)
- ITS Art & NFT Protocol Concept (Concept DOI, always latest): [10.5281/zenodo.24093654](https://doi.org/10.5281/zenodo.24093654)
- Individual Tech Seal (ITS): [10.5281/zenodo.24055640](https://doi.org/10.5281/zenodo.24055640)
- TGO Framework: [10.5281/zenodo.24056813](https://doi.org/10.5281/zenodo.24056813)
- DNS-Mesh: [10.5281/zenodo.24660460](https://doi.org/10.5281/zenodo.24660460)
- NFO: [10.5281/zenodo.24698749](https://doi.org/10.5281/zenodo.24698749)
