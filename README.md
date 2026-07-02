# Zero-touch onboarding + joiner-mover-leaver automation (case study)

The production identity lifecycle system I designed, built, and ran at a 1,000+ employee public SaaS company. Employer code stays private; this documents the architecture, the operating model, and the results. The reusable code patterns behind this design live in my okta-as-code repo.

## The problem

Every new hire meant hours of manual IT setup: account creation, app provisioning, group assignments, device imaging. Day-one failures were routine, offboarding was manual and slow, and access reviews kept finding permissions people should have lost when they changed roles.

## The joiner flow (zero-touch)

Hire event in Workday -> Okta account created automatically -> group rules assign birthright access by role, department, and location -> SCIM provisions the apps -> Apple Business Manager auto-enrolls the laptop into MDM with the right configuration profiles -> device ships to the new hire ready to use.

Day one: the person opens the laptop, signs in once, and everything works. No tickets, no imaging bench, no checklist.

## The mover flow (the part everyone forgets)

When someone changes role or department, Workday attribute changes flow to Okta and the group rules re-evaluate automatically. Access they need gets added; access they no longer qualify for gets removed. That removal half is what keeps the environment least-privilege instead of letting permissions pile up over careers.

## The leaver flow

Termination in Workday -> Okta deactivation -> sessions revoked, app accounts deprovisioned via SCIM, licenses reclaimed, and a clean audit record of what was removed and when. Fast, complete offboarding stopped being a fire drill and became a control we could prove.

## The operating model

The automation was the easy half. What made it durable:

- Clear ownership across IT, HR, and Security for each step of the chain
- An escalation path for failed provisioning so edge cases surfaced instead of silently breaking
- Success metrics: time-to-productive for new hires, manual touches per onboard, and day-one ticket volume

## Results

- Manual IT touches per onboard dropped to nearly zero
- Day-one tickets effectively disappeared, onboarding stopped showing up in our metrics
- Clean joiner-mover-leaver evidence for SOC 2 access-control audits
- The system absorbed hiring waves without adding IT headcount

## Notes

Built with Okta (SAML, SCIM, group rules, Workflows), Workday as the HR source of truth, Apple Business Manager, and Jamf/Kandji/Intune for device management, with custom automation in Python and Okta Workflows.
