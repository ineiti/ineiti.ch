+++
date = '2026-12-10T12:00:00+01:00'
draft = true
title = 'To break or not to break'
description = 'What the "cryptography is broken" announcements of the AI labs mean, who should care, and why we are not doomed'
showTableOfContents = true
categories = ['Cryptography', 'Technology']
tags = ['Cryptography', 'Post-Quantum', 'Quantum Computing', 'Security']
+++

*Do you want to learn the difference of a "bombshell" for a cryptographer and for a sysadmin? Wonder what all those announcements of "cryptography is broken" by AI labs are about? Are you hungry for some "WE ARE NOT DOOMED" text? Welcome!*

TLDR: The UK NCSC writes [\[16\]](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography) that enterprises should know what keys they're using in their enterprise by 2028, replace the most important ones with post-quantum secure cryptography by 2031, and the rest of them by 2035 [\[17\]](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines). If you are not responsible for your IT security, go read some comics [\[1\]](https://www.smbc-comics.com/comic/the-talk-3)...

During November-December 2026, Anthropic and OpenAI made several announcements of mathematical discoveries by their LLMs. The most outstanding is probably the proof of the Riemann Hypothesis, but two were directly related to cryptography: one, which has been made public, and which relates to the security of post-quantum cryptography, and another one, which is still kept under wraps, which supposedly touches classical cryptography. What is behind these announcements? Who should care?

- If you don't know the difference between cryptographic signatures, encryption, elliptic curves, RSA, post-quantum algorithms, here is a [cryptographic primer](#cryptographic-primer)

- What does it mean when somebody writes that [cryptography is broken](#cryptography-is-broken)?

- If you're [storing data](#encrypting-data) and want it to stay secret after 2035

  - be sure to do [basic security](#basic-security)

  - be wary of [harvest now, decrypt later](#harvest-now-decrypt-later)

- Regarding signatures, e.g., internet certificates, document signatures, electronic identities, there is some more time - [the signing leeway](#the-signing-leeway)

- Finally a small explainer of the [timeline to go post-quantum](#timeline-to-go-post-quantum) of the UK NCSC

## Cryptographic Primer

Cryptography is the science of keeping things secret and secure. Most of the cryptographic operations involve the following:

- Hashing - creating a practically unique fingerprint (a *hash*) for a document of any length. You give your document, image, video, whatever digital data to a hashing function, and you get a *hash*, which is often 32 bytes of data

- Signing - creating a *signature* to approve a hash. The *signature* can be *verified* to be correct or not

- Encrypting - converting clear text to gibberish which can only be decrypted with the appropriate tools

For this blog post we concentrate on asymmetric crypto, and leave aside the symmetric crypto like AES, ChaCha, and others. The reason is that symmetric crypto so far has had no attacks which make us worry that it’s broken. Some even suppose that the human race will end before asymmetric crypto is broken (<https://eprint.iacr.org/2019/1492.pdf>)

<img src="./encryption-keys.png" width="451" alt="Encryption: the private key opens the padlock, the public padlock closes a vault of data; deriving the padlock from the key is easy, the reverse is very difficult">

### Mathematical Notions - Simplified

Scott Aaronson wrote a nice blog entry (Every Call [\[2\]](https://scottaaronson.blog/?p=10387)) where he pointed out that cryptographers, and most scientists, live in a very different world than the rest of the world: it is difficult to say what the implications of a "bombshell" announcement is. For a cryptographer it might shatter their foundations, while it will not impact the user of these algorithms: whether their keys are broken in 10 times the age of the universe, or merely in the age of the universe doesn't matter to them...

I'll present two mathematical notions which are important for this discussion: *Complexity Classes* and *Growth-rate terms*. Here is the diagram for the complexity classes from Wikipedia:

<img src="./complexity-classes.png" width="398" alt="Complexity classes: P inside NP and BQP, NP-complete inside NP, all inside PSPACE; factorisation in BQP via Shor; lattices uncertain">

Very roughly, one can say that problems in *P* are to be avoided for cryptography, as they're easy to solve. Problems in *NP* are preferable. If possible, bounded-error quantum polynomial time (BQP) should be avoided, because problems in this complexity class give an advantage to a quantum computer. The sweet spot is a problem in NP but outside BQP. Surprisingly, NP-hard problems are not used: they are only hard in the worst case, while cryptography needs every randomly chosen key to be hard.

Another important measure of an algorithm is the *Growth-rate term*:

- *Polynomial* - n², n³, n<sup>k</sup> with *n* being the size of the key - to be avoided

- *Sub-exponential* - super-*polynomial*, but sub-*exponential* (e.g. breaking RSA on a classical computer) - depending on the arguments it can be OK.

- *Exponential* - 2<sup>n</sup>, 2<sup>cn</sup> (e.g. breaking elliptic curves on a classical computer) - the best of all

Ideal algorithms have an *exponential* growth rate relative to the key size. So if a fast enough computer is created, increasing the key size makes the algorithm safe again. For *sub-exponential* growth rate, it depends: it can be so that the arguments make it close enough to *exponential* that an increase in key size still makes a safe algorithm. Consult your local cryptography expert for more details :)

The *Complexity Classes* and *Growth Rates* are linked like this:

- Complexity class *P* has always a *polynomial* *growth rate*

- Complexity class *NP* without *P* is believed to have a *sub-exponential* or *exponential* growth rate, so does *NP-hard*

- Complexity class *BQP* executed on a quantum computer has a *polynomial* *growth rate*

### Asymmetric Cryptography

As a simplification, we can say that *signing* and *encryption* use asymmetric cryptography. This is a wonderful mathematical tool which is based on *one way functions*: these are special functions which are very easy to do in one way, but impossible to do in the other way. And here it starts:

- what does *impossible* mean here? For asymmetric cryptography to work, the other way must not be impossible, but rather *very hard*! Like *very very hard*!

- the problem should have an *exponential* growth rate related to the key size: doubling the key size should make it much harder to solve the problem

- the *private key* is random and has to be kept secret, but it is easy to create the corresponding *public key*

- if you have a *public key* without the *private key*, it is *impossible*, or rather *very very hard*, to find the *private key*. The best known attacks are cleverer than guessing, but still hopeless

In 2026, if you buy GPUs for 1 million USD, and want to break ONE RSA-2048 *public key* to find the *private key*, it will take you about 26 billion years, about twice the age of the universe [\[15\]](https://saweis.net/posts/rsa-896.html)! But you can do better and employ Moore!

#### Breaking Asymmetric Keys with Moore's Law

Moore's law is an observation from the 1960's regarding the number of transistors on a chip. David House suggested that performance doubles every 18 months. During the last few years, both have slowed, to roughly a doubling every 2–3 years (https://epoch.ai/publications/trends-in-gpu-price-performance). If we take the most optimistic doubling every 2 years, suppose that this doubling also applies to operations per cost and continues forever (which it probably won't), and we ignore other fundamental physical properties (e.g., the energy needed to flip a bit) and the energy it takes to do the calculations, we can draw a figure which shows how long it takes to break asymmetric crypto in a given year:

![Model: RSA-2048 = 26 billion years on a $1M cluster in 2026, extrapolated from the RSA-896 record \[15\]; speed doubling every 2 years](./rsa-2048-moore.png)

*Model: RSA-2048 = 26 billion years on a \\$1M cluster in 2026, extrapolated from the RSA-896 record [\[15\]](https://saweis.net/posts/rsa-896.html); speed doubling every 2 years*

Interestingly, starting in 2026 to break an RSA-2048 key is not worth it: you better wait until 2092, and then start cracking. This will take you about 2.9 years (the doubling time divided by ln 2, see [How the charts were calculated](#how-the-charts-were-calculated)) until 2095. Starting before will not give you an advantage, neither will starting later.

As long as there are only classical computers, it is quite easy to solve this problem: increase the size of the key! Every *one way function* has a parameter which describes the size of the keys used. For RSA, the currently suggested key size is 3072, or even 4096. If these keys can be broken fast, one can use a key size of 8192. Even with the *sub-exponential growth rate* of RSA, going from RSA-4096 to RSA-8192 doesn't just double the time to crack a key: it multiplies it by about 2⁵²!

![Model: RSA-2048 = 26 billion years on a $1M cluster in 2026 \[15\]; larger keys scaled by raw GNFS estimates \[12\]; speed doubling every 2 years](./rsa-key-sizes.png)

*Model: RSA-2048 = 26 billion years on a \\$1M cluster in 2026 [\[15\]](https://saweis.net/posts/rsa-896.html); larger keys scaled by raw GNFS estimates [\[12\]](https://en.wikipedia.org/wiki/General_number_field_sieve); compute/price doubling every 2 years*

### Quantum Computers

Without going into much details, quantum computers promise a new set of tools to solve mathematical problems. Regarding cryptography, two known algorithms on quantum computers are relevant: Shor and Grover. Both provide a significant speedup to solve certain kinds of hard mathematical problems under certain circumstances. That's very hand-wavy, so let's look at two of the most commonly used *one way functions*:

RSA and elliptic curves, the basis for the most commonly used asymmetric cryptographic algorithms, can be solved more easily with quantum computers than with classical computers. Using quantum computers, the growth rate related to the key size drops from *exponential* to *polynomial*. This means that the time to crack RSA-4096 or RSA-8192 with a quantum computer only increases by a factor of 4-8x!

Instead of needing eons to reverse these functions, a hypothetical large-scale, fault-tolerant, fast quantum computer could solve the same problem within days, or even hours. And increasing the key size will not make the problem go away. Bernstein showed in a paper that it's theoretically possible to make RSA secure against quantum computers, but that it would be impractical [\[18\]](https://eprint.iacr.org/2017/351).

![Classical model as in the chart above; quantum estimates from the text below (2028 to never, 60% by 2040)](./rsa-vs-quantum.png)

*Classical model as in the chart above; quantum estimates from the text below (2028 to never, 60% by 2040)*

There are a lot of estimates when quantum computers will be able to invert these *one way functions*, but so far there are still many problems to solve:

- the number of qubits available is still too low to solve these problems

- the quality of the qubits doesn't allow to finish the calculation

- the speed of the operations on the qubits needs to improve

Estimates on when these problems will be solved range anywhere between 2028 and never, with a 60% chance by 2040. The longest-running expert survey on this question is the yearly Quantum Threat Timeline Report of the Global Risk Institute [\[19\]](https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/).

<img src="./quantum-landscape.png" width="600" alt="Landscape of Quantum Computing in 2026: today's machines sit far below the qubit counts and error rates needed to break RSA or ECC">

*Figure: Sam Jaques, "Landscape of Quantum Computing" (CC BY) [\[10\]](https://sam-jaques.appspot.com/quantum_landscape)*

### Post-Quantum Cryptography

Because of the fear of quantum computers, the NIST has asked the cryptographic community to propose algorithms which don't give quantum algorithms an advantage in the growth rate. Looking at the complexity diagram above, the goal is to find an algorithm which is in NP, and outside of BQP and P. There are three proposed algorithms by the NIST, the two most commonly used in 2026 are:

- ML-KEM to replace asymmetric encryption

- ML-DSA to replace asymmetric signatures

Both work very similar to the RSA and elliptic curve algorithms: there exists a *one way function* which transforms a *private key* into a *public key*. This *one way function* is very hard to invert. For ML-KEM and ML-DSA, it was thought that the growth rate is *exponential*, even when using quantum computers. As we'll see in the next paragraph, the *bombshell* [\[3\]](https://scottaaronson.blog/?p=10379) attack [\[4\]](https://cirg.org/statements/1/) on ML-KEM doesn't really matter for real systems...

## Cryptography is Broken

OK, let's get to the interesting part: what does it mean when somebody says *CRYPTOGRAPHY IS BROKEN*? First of all we need to make sure to understand WHO says this:

1.  for a *cryptographer*, this means that some of the basic assumptions turned out to be wrong

2.  for a *big company*, this means that they have the opportunity to sell you something

3.  for a *user*, this means that somebody can decrypt their data without the private key, or that internet connections can be read by an adversary

Luckily for us, all the announcements during October-December 2026 about *CRYPTOGRAPHY IS BROKEN* touched 1., and of course all the companies made sure to use it for 2.! Here is the stock value of Anthropic - their first announcements were around the 24th of November, just before the stock went up again...

<img src="./anthropic-stock.png" width="417" alt="Anthropic stock price over one month: a dip around 23-24 November 2026, then a rise in early December">

The first announcement, where they found out that post-quantum cryptography is BROKEN, meant that the growth rate of one of the fundamental problems used for ML-KEM is not *exponential*, but *sub-exponential* with regards to the key size when using a quantum computer. However:

- the growth rate is *sub-exponential* in a way which gives the quantum computer very little advantage for our problems! [\[11\]](https://secria.me/blog/is-ml-kem-broken/)

- the quantum computer would be so large, that our universe couldn't contain it (Cloudflare [\[5\]](https://blog.cloudflare.com/pq-is-still-safe/), Riedinger [\[6\]](https://arxiv.org/abs/2612.02416)). So slow that it would take many times the age of the universe to solve it (CIRG estimate: far more than 2<sup>1000</sup> operations [\[4\]](https://cirg.org/statements/1/))!

For 3., this means that using a classical computer to break ML-KEM is faster than using this proposed quantum computer!

The second announcement is mostly a rumour about a classical attack on 256-bit elliptic curves (like P-256 and Curve25519), not RSA. The public doesn't really know what is going on. Which includes me, the author of this blog :) The most accurate guesses I could find are (summarised in [\[7\]](https://postquantum.com/security-pqc/256-bit-elliptic-curves-broken/)), which describe that instead of needing to calculate on the order of n<sup>1/2</sup>, it is enough to calculate on the order of n<sup>1/3</sup>. Here is what that means:

![Work: Pollard rho √n (P-256 2^128, P-384 2^192); rumoured attack ∛n (P-256 2^85; P-384 would drop to ~2^128, the P-256 line) \[7\]. Assumes $1M of GPUs at 4·10^12 curve operations/s in 2026 \[14\]](./elliptic-curves.png)

*Work: Pollard rho √n (P-256 2<sup>128</sup>, P-384 2<sup>192</sup>); rumoured attack ∛n (P-256 2<sup>85</sup>; P-384 would drop to ~2<sup>128</sup>, the P-256 line) [\[7\]](https://postquantum.com/security-pqc/256-bit-elliptic-curves-broken/). Assumes \\$1M of GPUs at 4·10<sup>12</sup> curve operations/s in 2026 [\[14\]](https://github.com/hevnsnt/collider)*

So, if this rumour turns out to be true, for 1 million USD of compute, you have to start in 2059 to find the *private key* of a P-256 *public key* in 2062.

## Encrypting Data

So you decided that your data is REALLY important, and needs to be safe for more than 10 years in the future. This can be for example voting data, or medical data, or of course military data. Lots of other data don't fall under this category: most emails, data which is public anyway, and many more. Let's see what your best actions are!

### Basic Security

First of all, if you read IT security news, every day there are multiple companies who get their data stolen. This data is most of the time not even encrypted! So changing the cryptographic algorithm doesn't help anything. Other attacks, like the one on the Swiss hoster Infomaniak in December 2026 [\[20\]](https://www.inside-it.ch/infomaniak-meldet-datendiebstahl-20261208), include the data AND the keys. If you have better keys, but they get stolen in the attack, there is no advantage! So:

- Start with basic security best practices (e.g. the OWASP Top 10 [\[21\]](https://owasp.org/www-project-top-ten/))

- Decide which data needs to be protected in what way

Generally speaking, if most of your work happens on the Google / MS365 cloud anyway, you don't need to worry: your provider can be compelled to hand it over to the US government, so PQ encryption in transit is not your weakest link. The same if you read your emails on outlook.com: there is nothing to protect there.

Of course you can decide to take back control of the data by implementing digital autonomy! And then you can start to worry about how you want to protect your data!

### Harvest now, Decrypt Later

As of 2026, even in the worst case, decrypting data without the private key is VERY hard. Not impossible, but VERY VERY hard, as can be seen in the elliptic-curve figure above - currently in the order of 300 billion USD PER KEY for decrypting in 1 year, and only for elliptic-curve keys if the rumour holds ([\[7\]](https://postquantum.com/security-pqc/256-bit-elliptic-curves-broken/) guesses a range from \\$12 million to \\$860 billion)! But this will change over time, for this reason big organisations like NSA started to store data now, in the hopes of being able to decrypt it later [\[22\]](https://www.europol.europa.eu/cms/sites/default/files/documents/Harvest-now-decrypt-later.pdf)!

This means that if you store data encrypted now, or transfer encrypted data over the internet, there is a non-negligible probability that a quantum computer can decrypt it around 2040 (the 60% estimate), long before classical computers could: with 1 million USD of classical hardware, even the rumoured attack on P-256 only succeeds around 2062, and RSA-2048 around 2095.

Data which needs to be kept secure for longer than 10 years include:

- medical data

- election results

- military data

For this data, the best moment to move to post-quantum encryption was YESTERDAY! Here you really need to worry, and I hope that you already worried a long time ago and started moving all your encryption to ML-KEM or something like that! Heed the warnings, read all the announcements of the big companies who want to make money, hire them, and secure your data!

## The Signing Leeway

All of this is much less a problem for digital signatures: even if someone can fake my digital signature in 10 years, the signatures I made until then are still trustworthy, as long as one can prove when they were made. So shortly before reversing the *one way functions* becomes feasible, important signed documents need to be re-protected: they get a fresh timestamp made with a stronger, post-quantum algorithm, proving that the old signature existed while it was still secure. This is standardised as timestamps (RFC 3161 [\[8\]](https://www.rfc-editor.org/rfc/rfc3161)) and long-term archive evidence records (RFC 4998 [\[9\]](https://www.rfc-editor.org/rfc/rfc4998)), and it leaves more time for the encryption part. The exception are long-lived keys that will keep signing in the future, like root certificates and firmware signing keys: these need to move to post-quantum early.

## Timeline to go Post-Quantum

As a wrap-up, here is a short summary of what the UK NCSC proposes as a timeline. This applies to most of the small and medium size companies in the world, who don't have any specially sensitive data, who store their data on a Google or MS365 cloud:

- *By 2028*, have an inventory of which keys you're using where. This means going through the systems, creating a list of all the places you're using cryptography, and writing down what is used

- *By 2031*, having moved the most critical systems to post-quantum cryptography. For the VERY critical systems, which need more than 10 years of security, this is probably too late. But for employers data, contracts, and other mission-critical data, this is still a good date.

- *By 2035*, all the systems should use post-quantum cryptography

This also means that if you buy any software or hardware now, you need to make sure that this already includes the possibility to move to post-quantum cryptography by 2031. So this needs to be part of the new contracts you sign, starting NOW.

## Conclusion

This blog post has been written because of the rumours of big AI companies that they broke cryptography and that we should migrate to post-quantum cryptography NOW. One of the only organisations who kept a calm head is the UK NCSC [\[16\]](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography) whose “urgent action” doesn’t propose a new timeline, but insists that the existing timeline is necessary and should not be extended.

Also, the published and the rumoured attacks still put the breaking point of asymmetric cryptography well to the end of this century. The only changing event would be the development of large-scale, high-quality, fast quantum computers.

One category which is not touched by these announcements are organisations with long-term sensitive data: medical, election, military. For these organisations, they should move to post-quantum cryptography as soon as possible, but not because of these new attacks, but because of the possibility of quantum computers.

## Links

- \[1\] SMBC, "The Talk": <https://www.smbc-comics.com/comic/the-talk-3>
- \[2\] Scott Aaronson, "Every Call": <https://scottaaronson.blog/?p=10387>
- \[3\] Scott Aaronson, Shtetl-Optimized, "HOLY SHIT HOLY SHIT HOLY SHIT HOLY SHIT": <https://scottaaronson.blog/?p=10379>
- \[4\] CIRG, Statement 1: <https://cirg.org/statements/1/>
- \[5\] Cloudflare, "Post-quantum cryptography is still safe": <https://blog.cloudflare.com/pq-is-still-safe/>
- \[6\] Ralf Riedinger, "Thermodynamic limits of a quasi-polynomial quantum algorithm for module lattices": <https://arxiv.org/abs/2612.02416>
- \[7\] PostQuantum.com, 256-bit elliptic curves rumour: <https://postquantum.com/security-pqc/256-bit-elliptic-curves-broken/>
- \[8\] RFC 3161, Time-Stamp Protocol: <https://www.rfc-editor.org/rfc/rfc3161>
- \[9\] RFC 4998, Evidence Record Syntax: <https://www.rfc-editor.org/rfc/rfc4998>
- \[10\] Sam Jaques, Landscape of Quantum Computing: <https://sam-jaques.appspot.com/quantum_landscape>
- \[11\] Secria, "Is ML-KEM broken?" (why the attack weakens as the module rank grows): <https://secria.me/blog/is-ml-kem-broken/>
- \[12\] Wikipedia, General number field sieve: <https://en.wikipedia.org/wiki/General_number_field_sieve>
- \[13\] Wikipedia, Pollard's rho algorithm for logarithms: <https://en.wikipedia.org/wiki/Pollard%27s_rho_algorithm_for_logarithms>
- \[14\] collider (RCKangaroo benchmarks, ~8 GKeys/s on an RTX 4090): <https://github.com/hevnsnt/collider>
- \[15\] Stephen A. Weis, "RSA-896" (19 September 2026): <https://saweis.net/posts/rsa-896.html>; listed in Wikipedia, RSA Factoring Challenge: <https://en.wikipedia.org/wiki/RSA_Factoring_Challenge>
- \[16\] NCSC, "NCSC advises urgent action on migration to post-quantum cryptography" (2 December 2026): <https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography>
- \[17\] NCSC, "Timelines for migration to post-quantum cryptography": <https://www.ncsc.gov.uk/guidance/pqc-migration-timelines>
- \[18\] Bernstein, Heninger, Lou, Valenta, "Post-quantum RSA" (PQCrypto 2017, with a 1-terabyte key): <https://eprint.iacr.org/2017/351>
- \[19\] Global Risk Institute and evolutionQ, "Quantum Threat Timeline Report 2025": <https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/>
- \[20\] Inside IT, "Cyberangriff auf Infomaniak" (8 December 2026): <https://www.inside-it.ch/infomaniak-meldet-datendiebstahl-20261208>
- \[21\] OWASP Top 10: <https://owasp.org/www-project-top-ten/>
- \[22\] Europol, "Harvest now, decrypt later": <https://www.europol.europa.eu/cms/sites/default/files/documents/Harvest-now-decrypt-later.pdf>

## How the charts were calculated

All charts use one simple model: a fixed budget (\\$1M of hardware), a starting time to crack one key in 2026, and computing speed at a given cost that doubles every 2 years (https://epoch.ai/publications/trends-in-gpu-price-performance). The model ignores energy limits, algorithmic progress and quantum computers (shown only as the grey area in the figures above).

### Time to crack, by start year

If cracking a key takes $T_0$ years with 2026 hardware, then starting in year $s$ takes:

$$
T(s) = T_0 \cdot 2^{-(s - 2026)/2}
$$

### Optimal start

The key is broken at $s + T(s)$. Setting the derivative to zero gives the best year to start:

$$
s^* = 2026 + 2 \log_2\left(\frac{T_0 \ln 2}{2}\right), \qquad T(s^*) = \frac{2}{\ln 2} \approx 2.9 \text{ years}
$$

The optimal run always lasts doubling time ÷ ln 2 ≈ 2.9 years, whatever the key. Each extra factor $2^k$ of work moves the best start $2k$ years later.

### Age-of-the-universe cut-off

A curve is only drawn once $T(s)$ falls below 13.8 billion years, i.e. from $s = 2026 + 2 \log_2(T_0 / 1.38 \cdot 10^{10})$.

### RSA: work and starting time

The work for RSA uses the general number field sieve (GNFS) [\[12\]](https://en.wikipedia.org/wiki/General_number_field_sieve), the best known classical factoring algorithm, with the o(1) term ignored:

$$
L(n) = \exp\left( (64/9)^{1/3} (\ln n)^{1/3} (\ln \ln n)^{2/3} \right)
$$

The RSA-2048 starting point comes from the RSA-896 record [\[15\]](https://saweis.net/posts/rsa-896.html), the largest number of the RSA Factoring Challenge factored so far: Stephen A. Weis factored this 896-bit (270-digit) number on 19 September 2026 with a GPU port of CADO-NFS, using about 30 GPU-years on NVIDIA H100 GPUs (a 10-day run, with up to 2,048 GPUs during the 4 days of sieving). By the GNFS formula, RSA-2048 needs about 3.5·10<sup>10</sup> times more work, so roughly 10<sup>12</sup> GPU-years. \\$1M buys about 40 H100 GPUs (at ~\\$25,000 each), which gives about 26 billion years in 2026, about twice the age of the universe. Larger keys are scaled by their extra GNFS work.

| Key      | GNFS work | Time in 2026  | Best start | Broken |
|----------|-----------|---------------|------------|--------|
| RSA-2048 | 2<sup>117</sup>     | 2.6·10<sup>10</sup> years | 2092       | 2095   |
| RSA-3072 | 2<sup>139</sup>     | 1·10<sup>17</sup> years | 2136       | 2139   |
| RSA-4096 | 2<sup>156</sup>     | 2·10<sup>22</sup> years | 2171       | 2174   |
| RSA-8192 | 2<sup>208</sup>     | 1·10<sup>38</sup> years | 2275       | 2278   |

### Elliptic curves: work and starting time

The best known classical attack on an elliptic curve with an n-bit group is Pollard's rho [\[13\]](https://en.wikipedia.org/wiki/Pollard%27s_rho_algorithm_for_logarithms), about √(2<sup>n</sup>) = 2<sup>n/2</sup> curve operations. The rumoured attack [\[7\]](https://postquantum.com/security-pqc/256-bit-elliptic-curves-broken/) is about the cube root, 2<sup>n/3</sup>. The time assumes \\$1M of GPUs doing 4·10<sup>12</sup> curve operations per second in 2026: about 500 RTX 4090 GPUs at ~\\$2,000 each, each doing ~8 billion point additions per second with the open-source RCKangaroo solver [\[14\]](https://github.com/hevnsnt/collider).

| Key and attack                           | Work  | Time in 2026  | Best start |
|------------------------------------------|-------|---------------|------------|
| P-256, rumoured ∛n                       | 2<sup>85</sup>  | 300,000 years | 2059       |
| P-256, Pollard rho √n (= P-384 rumoured) | 2<sup>128</sup> | 3·10<sup>18</sup> years | 2145       |
| P-384, Pollard rho √n                    | 2<sup>192</sup> | 5·10<sup>37</sup> years | 2273       |

### Caveat: two different cost units

The two models count different operations: RSA in H100 GPU-years extrapolated from a real factoring record [\[15\]](https://saweis.net/posts/rsa-896.html), elliptic curves in RTX 4090 point additions from a public benchmark [\[14\]](https://github.com/hevnsnt/collider). Each is sourced, but they are not directly comparable, and both ignore algorithmic progress and the cost of energy.
