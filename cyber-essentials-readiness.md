# Cyber Essentials Readiness — a fictional SME self-assessment

A learning project: I took a fictional 25-person UK professional-services firm
("Northgate Advisory" — invented for this exercise, not a real client) and assessed
it against the five Cyber Essentials technical controls, then mapped each control
to ISO/IEC 27001:2022 Annex A themes and NIST CSF functions. The point is the
method a GRC analyst uses before an assessment: scope honestly, gather evidence,
and fix the gaps that fail you before you pay for certification.

Cyber Essentials is the UK government-backed baseline scheme (NCSC requirements,
administered by IASME). The current requirements document is *Cyber Essentials:
Requirements for IT Infrastructure v3.3* (April 2026). I am not a Cyber Essentials
assessor and this is not a certification — it is a readiness exercise written
from study.

## Step 1 — Scope before controls

Most readiness failures are scope failures. For Northgate Advisory I defined:

- **In scope:** 25 staff laptops (office and home), 6 company phones, the office
  network and router, email and file-storage cloud services, and every account
  that can reach them — including two directors' personal laptops used for work.
- **Out of scope (documented, with a reason):** the guest Wi-Fi network, which is
  separated from the office network and holds no company data.
- **The uncomfortable find:** the directors' personal laptops were originally
  left out "because they are personal". If a device accesses company data, it is
  in scope. Excluding it does not reduce risk; it just hides it from the assessor.

## Step 2 — The five controls, assessed

| Control | What good looks like | Northgate today (fictional) | Gap / evidence to gather |
|---|---|---|---|
| 1. Firewalls | Boundary firewall correctly configured; default admin passwords changed; admin interfaces not exposed to the internet; inbound rules documented and pruned; software firewall on devices used away from the office | Office router in place, but its admin password was never changed and two old port-forwarding rules nobody could explain | Change default password; remove or justify every inbound rule; screenshot/export the rule set as dated evidence |
| 2. Secure configuration | Only necessary software and accounts; default passwords changed; auto-run disabled; devices lock automatically | Laptops mostly standard, but three ex-staff local accounts still present and screen lock set to "never" on two machines | Remove unused accounts; enforce screen lock; record the build checklist used for new laptops |
| 3. Security update management | Supported, licensed software only; automatic updates where possible; critical/high-risk fixes installed within 14 days of release | Auto-update on for the OS, but two laptops run an unsupported office suite and patching is "when people remember" | Replace unsupported software; turn on automatic updates everywhere; keep a simple patch log showing the 14-day window is met |
| 4. User access control | Unique accounts; least privilege; joiner/leaver process; separate admin accounts; MFA on cloud services where available | Shared "admin" login used by three people; one leaver's email account still active; MFA on email but not on file storage | Named accounts only; same-day leaver disable with a ticket record; MFA on every cloud service that offers it |
| 5. Malware protection | Anti-malware (or application allow-listing) active, up to date, on every in-scope device | Built-in protection on most laptops, but no central view — nobody can prove all 25 devices are covered | Central dashboard/report listing every device and its protection status, reviewed monthly |

The full checklist, with an evidence column and a priority for each item, is in
`cyber-essentials-checklist.csv`.

## Step 3 — How this maps to ISO 27001 and NIST CSF

Cyber Essentials is a floor, not a ceiling. Mapping it shows where the same work
also feeds a wider ISMS:

| Cyber Essentials control | ISO 27001 Annex A theme | NIST CSF function |
|---|---|---|
| Firewalls | Network security (segregation, filtering) | Protect — PR.AC / PR.PT |
| Secure configuration | Configuration management; asset management | Protect — PR.IP |
| Security update management | Technical vulnerability management | Identify/Protect — ID.RA, PR.IP |
| User access control | Access control; identity management | Protect — PR.AC |
| Malware protection | Protection against malware | Protect — PR.PT, Detect — DE.CM |

What Cyber Essentials does **not** cover is just as instructive: risk assessment,
incident response, backups and restore testing, supplier security, staff training
and governance all sit outside the five controls — which is why the other projects
in this portfolio (risk register, incident toolkit, mock audit) exist.

## What I learned

1. **Scope is a governance decision, not a technical one.** The directors'
   laptops were the biggest risk in the exercise and the easiest to rationalise away.
2. **Evidence beats intention, again.** "We patch quickly" failed the moment I
   asked for dates. A one-page patch log is worth more than a confident answer.
3. **The automatic-fail areas are process areas.** MFA on cloud services and
   14-day critical patching are exactly the things that drift when nobody owns
   them — so each control needs a named owner and a review date, like every
   other control in this repository.

*Sample organisation and findings are fictional and labelled as such. Framework
descriptions are summarised from the NCSC Cyber Essentials requirements for
learning purposes.*
