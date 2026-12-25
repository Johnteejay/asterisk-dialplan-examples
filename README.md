<div align="center">

![Project banner](assets/banner.svg)

# Asterisk Dialplan Examples

### Telephony Systems  |  Project Case Study

**John Adetoye** · Marketing and CRM Automation · Business Growth Systems

![Asterisk](https://img.shields.io/badge/Asterisk-34165C?style=for-the-badge) ![Dialplan](https://img.shields.io/badge/Dialplan-34165C?style=for-the-badge) ![IVR](https://img.shields.io/badge/IVR-34165C?style=for-the-badge) ![Queues](https://img.shields.io/badge/Queues-34165C?style=for-the-badge) ![Voicemail](https://img.shields.io/badge/Voicemail-34165C?style=for-the-badge)

[Behance Portfolio](https://www.behance.net/arieldigital2024) · [GitHub Profile](https://github.com/Johnteejay) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/)

</div>

---

## Project Snapshot

| | |
|---|---|
| **Project** | Asterisk Dialplan Examples |
| **Category** | Telephony Systems |
| **Built for** | Teams who need predictable call handling inside Asterisk |
| **Role** | System design, workflow architecture, implementation notes |
| **Stack** | Asterisk, Dialplan, IVR, Queues, Voicemail |
| **Focus** | Clear structure, reliable handover, follow up that does not depend on memory |

## The Problem

A dialplan grows one urgent fix at a time. Extensions, menus and queues end up tangled, and a small change breaks a route nobody remembered.

This is the part buyers usually feel first. The tools are already there, but they are not connected into one clear journey, so work falls between people and systems.

## The Brief

Build a clean set of dialplan patterns for extensions, IVR menus, queues and voicemail that can be read, reviewed and adapted safely.

## The Solution

The build is organised as one connected flow, so every step has an owner, a trigger and a next action.

```mermaid
flowchart LR
    N0["Inbound Call"] --> N1["Context Check"] --> N2["Menu Choice"] --> N3["Queue or Extension"] --> N4["Voicemail Fallback"]
```

### How it works

1. **Inbound Call** hands over cleanly to context check.
2. **Context Check** hands over cleanly to menu choice.
3. **Menu Choice** hands over cleanly to queue or extension.
4. **Queue or Extension** hands over cleanly to voicemail fallback.
5. **Voicemail Fallback** closes the loop, so nothing is left waiting without a next step.

## What Was Delivered In This Project

- Extension patterns
- IVR menu structure
- Queue routing pattern
- Voicemail handling
- Review notes for safe changes

## Key Decisions

- Separate contexts for inbound, internal and outbound
- Named destinations instead of hard coded jumps
- Fallback on timeout and invalid input

## Implementation Notes

- Structure first, tools second. The workflow is mapped before any settings are touched.
- Every entry point creates a record, so progress can be checked at any stage.
- Names, numbers and credentials in examples are placeholders. Real secrets never belong in a repository.
- The system is designed to be adapted to the tools a business already uses, rather than forcing a full rebuild.

## Testing Checklist

- [ ] Dial every menu option
- [ ] Check invalid input path
- [ ] Check after hours route
- [ ] Validate before production use

## Who This Helps

Teams who need predictable call handling inside Asterisk. If your current setup depends on memory, inboxes and manual chasing, this structure shows how it can be organised into a system your team can actually follow.

## Related Work

- [CRM Lead Follow Up Automation](https://github.com/Johnteejay/crm-lead-follow-up-automation)
- [Business Website Lead Capture System](https://github.com/Johnteejay/business-website-lead-capture)
- [VoIP PBX Architecture Lab](https://github.com/Johnteejay/voip-pbx-architecture-lab)
- [Full portfolio on Behance](https://www.behance.net/arieldigital2024)

---

<div align="center">

**John Adetoye**

I help coaches, consultants and business owners turn attention into clients through digital marketing, CRM automation and connected business systems.

[Behance](https://www.behance.net/arieldigital2024) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/) · johnadetoye8@gmail.com

</div>
