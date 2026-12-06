<!-- Banner -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=header&height=180&color=0:0d1117,100:1f6feb&text=Kamneev%20Singh&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=CS%20undergrad%20%C2%B7%20VIT%20Vellore%20%C2%B7%20New%20Delhi&descAlignY=60&descSize=18" alt="Kamneev Singh banner" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=620&lines=Hi%2C+I%27m+Kamneev.;CS+undergrad+at+VIT+Vellore.;I+like+finding+out+where+things+break." alt="Typing animation" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kamneev-singh-a740113a5)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kamneevsingh214@gmail.com)

</div>

```text
$ whoami
kamneev

$ ls ~/work
lexverify/  krypton-sdn/  code-search/  esp32-black-box/

$ echo $LOCATION
New Delhi, India
```

## About me

I'm Kamneev, a CS undergrad at VIT Vellore. I like problems where you can measure whether you got it right: does the search return the right statute, does the network actually block the attacker, does the cache ever serve an answer the law has already changed?

So I write the evaluation first, keep the experiments that failed in my reports, and trust the numbers over my instincts.

**Open to technical and research internships** in software engineering, AI/ML and systems.

## What I'm up to

Right now I'm interning at **QuantYog**, working on the TypeScript and PostgreSQL / CockroachDB side of the product and learning how distributed databases behave in production.

Away from the keyboard, I build hardware. My latest is a low-cost car black box on an ESP32: it keeps a tamper-evident drive log, confirms crashes with a second sensor so potholes don't count, and blocks the ignition if it detects alcohol. It's a working prototype, with more hardware on the way.

## Projects

| | |
|---|---|
| **[LexVerify](https://github.com/kamneevsingh410/LexVerify)**<br>*Python · FastAPI · PostgreSQL · pgvector · React* | Search over Indian statutes that knows when the law has changed. Combining pgvector and full-text search lifted NDCG@10 from 0.425 to 0.575 (small 14-query test set, details in the repo). A verified cache served 0% stale answers, against 23.5% for a fixed-threshold cache. |
| **[KRYPTON-SDN](https://github.com/kamneevsingh410/KRYPTON)**<br>*Python · Mininet · OpenFlow · Cryptography* | A file-transfer protocol where both the network switch and the server must approve each transfer. Signed single-use permits become temporary OpenFlow rules, and Merkle proofs reject tampered chunks before they are decrypted. Permits issue at 25.77 ms p95 on a Mininet testbed. |
| **[debug907](https://github.com/kamneevsingh410/VIT_DEBUG907)**<br>*Python · PyTorch · Sentence Transformers · SQLite · Docker* | Natural-language code search, built with a teammate for the Samsung PRISM GenAI Hackathon. NDCG@10 of 0.575 on CoIR AppsRetrieval with plain dense retrieval and 0.610 with a hubness correction. The report also records what didn't work: BM25 fusion and reranking made results worse. |

## Things I learned the hard way

- **A stronger model makes clever engineering hurt.** On code search, BM25 fusion, reranking and query cleanup all scored worse than plain dense retrieval. I measured them, then deleted them.
- **A silent default can cost you nearly half your score.** The same embedding model scored 0.32 through one loading path and 0.58 through another, because one of them quietly used the wrong pooling.
- **Authenticated encryption doesn't tell you a chunk is missing.** AES-GCM shows a chunk wasn't altered, not that it's the right chunk in the right place. That's why I added a Merkle tree.
- **Negative results belong in the write-up.** My retrieval reranker and conflict detector didn't help, and my report says so.

## Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=py,ts,cpp,react,fastapi,flask,pytorch,postgres,sqlite,docker,linux,git,gcp" alt="Skills" />
</p>

Also: ESP32, CAN / OBD-II, Mininet, Open vSwitch (OpenFlow), Wireshark, CockroachDB, sentence-transformers, pgvector, pytest.

## Get in touch

The fastest way is email: **kamneevsingh214@gmail.com**. I'm also on [LinkedIn](https://linkedin.com/in/kamneev-singh-a740113a5). If you've read one of my reports and think I got something wrong, I'd like to hear it.
