# CN Mail — Local Mail System

![CN Mail project branding](CN_Mail_Banner.svg)

**CS3001 Computer Networks | Project 12 | Fall 2026**

CN Mail is a Docker-based email system connecting `alpha.lab` and `beta.lab` through two Linux routers and three IPv4 subnets. It uses Postfix (SMTP), Dovecot (IMAP), BIND9 (DNS), SPF, DKIM and STARTTLS, with a Python Tkinter desktop GUI featuring purple light and dark themes and live SMTP transaction timings.

![Network topology](captures/final-evidence/07_Network_Architecture/CN12_Final_Network_Topology.png)

## Setup and reproducibility

Requirements: Ubuntu 24.04, Docker Engine with Compose v2, Python 3, Tkinter, and local lab credentials. Wireshark/TShark are useful for protocol analysis.

```bash
git clone https://github.com/Adil2723/Local-Mail-System-SMTP-IMAP-DNS-SPF-DKIM.git
cd Local-Mail-System-SMTP-IMAP-DNS-SPF-DKIM
sudo apt install python3-tk
```

On a fresh machine, first install Docker and its Compose plugin. The following image build order follows the repository Dockerfile dependencies; it has not been independently tested from a clean installation. Skip this step on the existing configured VM.

```bash
docker build -t cn12-nettools:local network
docker build -t cn-mail-lab-tools:local .
docker build -t cn-mail-lab-dns:local dns
docker build -t cn-mail-lab-mail-alpha:local mail-alpha
docker build -t cn-mail-lab-mail-alpha-dkim:local -f mail-alpha/Dockerfile.dkim mail-alpha
docker build -t cn12-mail-alpha-imap:local -f mail-alpha/Dockerfile.imap mail-alpha
docker build -t cn12-mail-beta:local beta
docker build -t cn12-mail-beta-imap:local -f beta/Dockerfile.imap beta
docker build -t cn12-mail-beta-spf:local -f beta/Dockerfile.spf beta
docker build -t cn12-mail-beta-dkim:local -f beta/Dockerfile.dkim beta
```

Provision `mail-alpha/dovecot/users` and `beta/dovecot/users` locally with `zaid:<SHA512-CRYPT hash>` and `adil:<SHA512-CRYPT hash>` respectively. Use Dovecot's `doveadm pw -s SHA512-CRYPT` to generate new lab password hashes interactively. Provision `mail-alpha/dkim/keys/mail.private` using the original matching key from secure local storage, or generate a new RSA DKIM key (selector `mail`) and replace the corresponding public TXT key in `dns/db.lab` before rebuilding the DNS image. Set permissions so the configured OpenDKIM service can read the key; do not publish secrets. Alpha's startup script provisions its lab TLS identity and exports the public certificate to the client volume. See the [architecture](Architecture.md) and service configurations for details.

On the configured VM, start the existing images:

```bash
sudo systemctl start docker
./run-cn12.sh up -d --no-build
./run-cn12.sh ps
```

Use the launcher, which combines all seven Compose configurations. Check local setup and startup logs before attempting a live demonstration.

## Launch GUI

Run in separate terminals from the repository root:

```bash
python3 cn12_demo_gui.py sender
```

```bash
python3 cn12_demo_gui.py receiver
```

Send from `zaid@alpha.lab` to `adil@beta.lab`, inspect the SMTP popup, then log into the receiver using the local mailbox password and refresh its inbox. See [GUI instructions](GUI_README.md).

## Verification

```bash
./run-cn12.sh exec -T client-alpha python3 - adil@beta.lab --starttls < smtp_client.py
./run-cn12.sh exec -T client-alpha python3 - < beta/scripts/spf_fail_probe.py
./phase5-dkim.sh verify
```

The negative SPF test should reject the unauthorized source. DKIM verifies signed content; a failed signature is detected, not necessarily rejected. Stop services after use with `./run-cn12.sh stop`.

## Evaluation and evidence

| Evaluation | Recorded result |
|---|---|
| Functional tests | 20/20 passed |
| Wireshark scenarios | 10 |
| Workload runs | 15 (5 conditions × 3 runs) |
| Workload messages | 15,000 delivered |
| Positive SPF / DKIM | 100% / 100% |
| SMTP stage measurements | 360 |
| STARTTLS comparison transactions | 60 |

Conditions: baseline, 100 ms added RTT, 200 ms added RTT, 2% configured packet loss and 1 Mbps bandwidth. Delivery latency and throughput are estimates/observations from the saved workload evidence. TLS was verified for the client-to-Alpha SMTP hop; IMAP uses plaintext in the isolated lab.

- [Architecture and addressing plan](Architecture.md)
- [PCAPNG traces](captures/final-evidence/03_Wireshark/Packet_Traces/)
- [Wireshark screenshots](captures/final-evidence/09_Screenshots_Review/)
- [Functional tests](captures/final-evidence/02_Functional_Tests/)
- [Performance results and scripts](captures/final-evidence/04_Performance_Experiments/)
- [Statistics and graphs](captures/final-evidence/06_Statistical_Analysis/)
- [AI-use disclosure](AI_Use_Disclosure.md)

## Repeat an experiment

On a configured lab with no other mail workload, confirm both mail queues are empty and both routers have no active netem/TBF impairment. The original runner has prior-run guards and assumes the original `captures/04_performance_tests` layout. For an independent baseline run, use the saved engine directly from the repository root:

```bash
SCRIPTS=captures/final-evidence/04_Performance_Experiments/Benchmark_Scripts
OUT="$PWD/captures/reproduction/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$OUT"
# Find the smtp-source executable inside the Alpha server.
./run-cn12.sh exec -T mail-alpha sh -c 'command -v smtp-source || find /usr/lib/postfix /usr/sbin -name smtp-source -type f 2>/dev/null'
# Set SOURCE to the executable path printed above.
read -r -p 'smtp-source path: ' SOURCE
python3 "$SCRIPTS/benchmark_engine.py" "$OUT" "$SOURCE" Baseline-Reproduction Baseline 0
```

For repeated trials, use a separate output directory and label for each run. Apply the router-link conditions documented in [Architecture.md](Architecture.md) and [the original runner](captures/final-evidence/04_Performance_Experiments/Benchmark_Scripts/run-performance.sh), record ping and qdisc state, run the engine with the matching condition and added RTT argument, then remove only the impairment added for that trial. Do not run concurrent workloads or overwrite original evidence. The supplementary measurement scripts are in [Additional Measurements](captures/final-evidence/05_Additional_Measurements/). These reproduction instructions are derived from the saved scripts, not a newly executed experiment.

## Submission documents

- [Original project proposal](project12_proposal.pdf)
- [Technical report (five pages)](Technical_Report.pdf)
- [Supporting evidence and annotated screenshots](Supporting_Evidence.pdf)
- [Architecture and addressing plan](Architecture.md)
- [AI-use disclosure](AI_Use_Disclosure.md)

## Team

Zaid Faraz and Muhammad Adil Saeed — FAST NUCES.

Educational proof of concept, not a production email system. Keep credentials, private keys and unreviewed evidence out of the public repository.
