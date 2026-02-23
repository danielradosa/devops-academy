# Task A – Production went down

## Scenario
**"App is down in production – what do you do first?"**

## Incident response process (step-by-step)

1. **Acknowledge + classify severity**
   - Confirm alert source (monitoring, customer reports, both).
   - Mark as Sev-1/critical if full outage.
   - Start incident channel/bridge and assign incident commander.

2. **Stabilize communication immediately**
   - Post first update: impact, scope, owner, next update ETA (e.g., 15 min).
   - Stop parallel/random changes by announcing incident freeze.

3. **Verify blast radius**
   - Is it global or one region/AZ?
   - Is it all endpoints or selected APIs/pages?
   - Check status page, edge/CDN, load balancer health, and synthetic checks.

4. **Check most likely failure domains (fast triage)**
   - **Recent changes**: deploys, config toggles, infra changes, secret rotation.
   - **Infrastructure**: cluster/node health, CPU/memory, disk pressure, network.
   - **Data dependencies**: DB, cache, queue availability and latency.
   - **Application**: pod restarts, 5xx spikes, error logs, saturation.

5. **Gather hard evidence before acting**
   - Compare "last known good" vs current release/config.
   - Inspect dashboards: traffic, latency, errors, saturation (Golden Signals).
   - Check logs with timeframe around first failure.

6. **Mitigate first, root cause second**
   - Choose fastest safe mitigation:
     - rollback release,
     - disable bad feature flag,
     - scale up critical services,
     - reroute traffic to healthy region,
     - fail over DB/read replicas if needed.
   - Confirm customer impact decreases after mitigation.

7. **Deep root cause analysis (after service recovers)**
   - Reproduce issue in staging if possible.
   - Identify technical root cause + contributing factors.
   - Document timeline (detection, triage, mitigation, resolution).

8. **Recovery validation**
   - Verify SLOs and key user journeys.
   - Watch error budget burn and 5xx trends for at least one stability window.

9. **Post-incident actions**
   - Write postmortem (blameless): root cause, detection gaps, action items.
   - Add prevention: tests, alerts, runbook updates, safer rollout policy.

## What I optimize for during outage
- Fast customer impact reduction.
- Clear communication cadence.
- Controlled decision-making under pressure.
- Evidence-based actions (not guesswork).
