## Ruslan Sabitov

Software Engineering student in Potsdam, Germany — final year. I work mostly in Python, and I am
building toward **ML for security**: detection engineering, where learned models replace and
complement hand-written rules.

**What I'd point you at first**

- 🔐 [**secure-order-protocol**](https://github.com/resonance777/secure-order-protocol) — I designed
  a signed application-layer protocol in Scapy, attacked it four ways (spoofing, tampering, replay,
  flooding), then defended it with a five-layer detection pipeline. Every attack was rejected, with
  pcap evidence. The interesting finding: every packet in the flood attack was *validly signed* —
  cryptography alone stopped none of it.
- 🧠 [**RAG Q&A system**](https://github.com/resonance777/ml-project) — team project where I owned the
  embedding and retrieval layer: section-aware chunking, MiniLM embeddings, FAISS exact
  cosine-similarity search, and an extractive fallback so the system degrades instead of erroring.
- 📈 [**stockpulse-flutter**](https://github.com/resonance777/stockpulse-flutter) — Flutter market
  tracker over two live REST APIs, with graceful degradation to cached data on quota or network
  failure, plus a [matching web build](https://github.com/resonance777/stockpulse-web).

**Currently** — Python · Scapy · Wireshark · FAISS · sentence-transformers · PyTorch · Flutter ·
Docker · Linux

**Looking for** a security or backend engineering internship in Germany, starting
01.09.2026. Reach me at ruslan.sabitov.dev@gmail.com.
