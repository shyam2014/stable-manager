# Bridlewise production architecture

**Goal:** a low-cost, serverless setup on AWS that costs close to nothing while idle and grows with each farm. Use this file together with [SPEC.md](SPEC.md).

**Status:** this is the plan only. Nothing is built or deployed yet.

## 1. Shape

```
Browser / phone / barn TV
   │  HTTPS
   ▼
CloudFront ──► S3 (web app: HTML, JS, CSS)
   │
   ├─► API Gateway (HTTP API) ──► Lambda (Node.js / TypeScript)
   │        ▲   JWT check                │
   │        │                            ├─► DynamoDB (all farm data, one table)
   │   Cognito (sign-in, roles)          ├─► SES (emails: invites, statements, receipts)
   │                                     ├─► Stripe API (payments; key in Secrets Manager)
   │                                     └─► Gemini API (optional AI features; key in Secrets Manager)
   │
   └─► Live updates: the client polls cheaply every 15–30 s to start; move to
       API Gateway WebSockets or AppSync later if needed
```

## 2. Choices and why

| Need | Choice | Why |
|---|---|---|
| Web hosting | **S3 + CloudFront**, the same pattern as cahoottechnologies.com | About $0, and already familiar |
| Domain | `app.bridlewise…` or `bridlewise.cahoottechnologies.com` via Route 53 | $0.50 a month per hosted zone |
| Sign-in | **Cognito user pools**, with groups `admin`, `trainer`, `display` and later `rider` | Free at small scale; handles passwords, MFA and resets |
| API | **API Gateway HTTP API + Lambda** | Pay per request; nothing to run while idle |
| Database | **DynamoDB on-demand**, single table, partition key `FARM#<farmId>` | Pay per request, no idle cost, and farm isolation is built into the key |
| Checks | The **same rules module** runs in the browser (instant feedback) and in Lambda (authoritative check on save) | One source of truth for Bridlewise checks |
| Email | **SES** | Cents per thousand emails |
| Payments | **Stripe** (Checkout or Payment Element) plus webhooks to Lambda | No card data on our servers; no monthly fee |
| Secrets | **Secrets Manager** or SSM Parameter Store | Keys never in code; Parameter Store's standard tier is free |
| Infrastructure | **AWS CDK (TypeScript)** in this repo | Repeatable; review changes before deploying |
| Backups | DynamoDB point-in-time recovery plus a nightly export to S3 | Cheap insurance |
| Monitoring | CloudWatch logs and alarms, AWS Budgets alerts at $10 and $25 | Catch errors and surprise costs |

## 3. Data layout (DynamoDB single table)

| Item | PK | SK |
|---|---|---|
| Farm settings | `FARM#<farmId>` | `SETTINGS` |
| Horse | `FARM#<farmId>` | `HORSE#<id>` |
| Lesson | `FARM#<farmId>` | `LESSON#<date>#<start>#<id>` (day queries by prefix) |
| Show | `FARM#<farmId>` | `SHOW#<start>#<id>` |
| Entry | `FARM#<farmId>` | `ENTRY#<showId>#<id>` |
| …other collections | `FARM#<farmId>` | `<TYPE>#<id>` |
| User membership | `USER#<sub>` | `FARM#<farmId>` (with role) |

- **Every Lambda takes `farmId` from the signed-in user's membership, never from the request body.** This is what keeps one barn from ever seeing another's data.
- Each item carries `updatedAt`. Writes use conditional checks so two people editing at once don't overwrite each other silently.

## 4. Environments
- **dev:** sample data only, and Stripe test keys.
- **prod:** created only when the first farm signs, with Stripe live keys after Stripe approves the account.
- Both live in the existing AWS organisation, with separate accounts or projects if possible, so a mistake in dev can't touch prod.

## 5. Estimated monthly cost

These are rough planning numbers. Check them in the AWS Pricing Calculator before committing.

| Item | Pilot (0–1 farms) | 5 farms | 25 farms |
|---|---|---|---|
| S3 + CloudFront | ~$0 | ~$1 | ~$3 |
| Cognito | $0 | $0 | ~$0–5 |
| API Gateway + Lambda | ~$0 | ~$1–3 | ~$5–15 |
| DynamoDB on-demand + backups | ~$0–2 | ~$3–8 | ~$15–40 |
| SES | ~$0 | <$1 | ~$1–3 |
| Route 53 | $0.50 | $0.50 | $0.50 |
| Secrets Manager (2 secrets) | ~$0.80 | ~$0.80 | ~$0.80 |
| CloudWatch | ~$0–2 | ~$2–5 | ~$5–15 |
| **AWS total** | **~$2–7** | **~$10–25** | **~$30–80** |
| Stripe | 2.9% + 30¢ per card payment; ACH about 0.8% capped at $5 | | |
| Gemini API (if used) | cents | a few dollars | depends on use |

**Revenue context:** at about $300 per farm per month, 5 farms bring in about $1,500 a month against roughly $25 of AWS.

**Avoid these, which charge even when idle:**
- NAT Gateway: about $32 a month or more.
- RDS or Aurora provisioned instances: $15–60 a month or more.
- Always-on EC2 or Fargate.
- Unused Elastic IPs.
- Interface VPC endpoints.

Keep Lambdas **outside a VPC** unless there's a specific need.

## 6. Tool split
| Work | Tool |
|---|---|
| Screen design, UI variations, visual polish; prototyping Gemini features | **Google AI Studio** (paid plan; sample data only) |
| Spec upkeep, rules engine, CDK infrastructure, Lambda API, auth, Stripe, tests, security review, integrating AI Studio output, deploys | **Claude Code** |
| Source of truth | **This GitHub repo.** AI Studio output is exported here and reviewed before merging. |

## 7. First milestones
1. Extract the Bridlewise checks into a standalone, tested module (`rules/`), shared by browser and server.
2. CDK stack: S3, CloudFront, Cognito, API, DynamoDB and budget alarms in **dev**.
3. Sign-in, farm creation and trainer invites.
4. Port the schedule, horses, people and arenas modules to the API.
5. The remaining modules, in the order in SPEC.md section 8.
