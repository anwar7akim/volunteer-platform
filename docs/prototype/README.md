# VolunTier Prototype Overview (Deliverable 2.2, section 5)

The prototype is a Spring Boot application with a REST API and a browser page. It uses an in-memory data store with demo data. It covers the high-priority features FR-001, FR-002, FR-003, FR-004 and FR-006.

## Run

Requires Java 17 or later and Maven.

```
mvn spring-boot:run   # open http://localhost:8080
mvn test              # 35 unit and API tests
```

Demo accounts (password `password`): `volunteer@voluntier.test`, `volunteer2@voluntier.test`, `coordinator@voluntier.test`, `admin@voluntier.test`.

## Screens and navigation

The tabs shown depend on the role of the signed-in user. Each screen shows the requirement ID and the test case IDs that cover it.

| Screen | Roles | Requirement | Test cases | Screenshot |
|---|---|---|---|---|
| Sign In | All | FR-001 | TC-001 to TC-007 | `screenshots/01-sign-in.png` |
| Opportunities (browse) | All | FR-002 | TC-008 to TC-012 | `screenshots/02-opportunities.png` |
| Opportunities (search) | All | FR-002 | TC-009 to TC-011 | `screenshots/03-search.png` |
| Opportunities (register) | Volunteer | FR-003 | TC-013 to TC-016 | `screenshots/04-register.png` |
| My Registrations (withdraw) | Volunteer | FR-004 | TC-017 to TC-019 | `screenshots/05-my-registrations.png` |
| Post Opportunity | Coordinator | FR-006 | TC-023 to TC-027 | `screenshots/06-post-opportunity.png` |

Flow: Sign In, then Opportunities. A volunteer can open My Registrations. A coordinator can open Post Opportunity. Sign Out returns to Sign In.

## Limits of this prototype

- Data is in memory. It resets when the application stops.
- Attendance, administration, notifications and My Volunteering are not built.
- The visual design is minimal.
