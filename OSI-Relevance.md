The [OSI (Open Systems Interconnections) Model](https://en.wikipedia.org/wiki/OSI_model) is a seven-layer framework that helps organize network communication protocols . Let's examine where each of these protocols falls within this structure.

### Classification Table

| Protocol | OSI Layer | Description |
| --- | --- | --- |
| TCP | Transport Layer (Layer 4) | Connection-oriented protocol ensuring reliable data delivery  |
| UDP | Transport Layer (Layer 4) | Connectionless protocol used for faster transmission without guaranteed delivery  |
| QUIC | Transport Layer (Layer 4) | Modern transport protocol designed for faster, secure communication  |
| HTTPS | Application Layer (Layer 7) | Secure hypertext transfer protocol used by browsers  |
| WSS | Application Layer (Layer 7) | WebSocket Secure protocol for bidirectional browser-server communication |
| Hypermedia | Application Layer (Layer 7) | Content format handled at the application layer  |


```mermaid
flowchart TD
    classDef app fill:#ff9999,color:#000000,stroke:#ff6666
    classDef trans fill:#99ff99,color:#000000,stroke:#66ff66
    
    subgraph App["Application Layer"]
        direction TB
        HTTPS["HTTPS"]:::app
        WSS["WSS"]:::app
        HYPER["Hypermedia"]:::app
    end
    
    subgraph Trans["Transport Layer"]
        direction TB
        TCP["TCP"]:::trans
        UDP["UDP"]:::trans
        QUIC["QUIC"]:::trans
    end
    
    App -->|"Encapsulation"| Trans
```


The diagram above illustrates how these protocols are organized across the OSI model layers. The green boxes represent Transport Layer protocols, while the red boxes show Application Layer protocols. The arrow labeled "encapsulation" demonstrates how Application Layer protocols (like HTTPS) wrap their data in Transport Layer protocols (like TCP) during transmission.

### Detailed Protocol Breakdown

1. **Transport Layer Protocols (Layer 4)**:
          - **TCP (Transmission Control Protocol)**: Ensures reliable, ordered delivery of data packets . Used when guaranteed delivery is required, such as file transfers.
  - **UDP (User Datagram Protocol)**: Provides connectionless service prioritizing speed over reliability . Ideal for real-time applications like video streaming.
  - **QUIC (Quick UDP Internet Connections)**: A modern transport protocol combining benefits of TCP and UDP . Designed for faster, secure web communications.


2. **Application Layer Protocols (Layer 7)**:
          - **HTTPS (Hypertext Transfer Protocol Secure)**: Enables secure communication between browsers and servers . Extends HTTP with encryption.
  - **WSS (WebSocket Secure)**: Secure version of WebSocket protocol, providing encrypted bidirectional communication between browsers and servers.
  - **Hypermedia**: Refers to content formats and structures handled at the application layer . Examples include HTML and multimedia content.