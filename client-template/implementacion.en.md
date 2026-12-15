# Deployment and operations for <client> · <process>

Use one record per [map](mapa-proceso.en.md) intervention. Preserve version history when permissions, rules or owners change. Reference approved sources instead of copying data or credentials.

## 1. Choose work to remove

- Area, owner, user and reviewer: <roles>. [Pilot](propuesta-piloto.en.md), map and ID: <references and version>.
- Deliverable and current workload: <volume, work and review minutes, errors, delays and source>. Which step could be removed or simplified before automation?
- Acceptable result and stopping condition: <measurable criterion, unacceptable error and decision maker>.

## 2. Assign responsibilities

Directio and the team decide what rules handle, where a model helps and what requires human judgment. Document when a rule suffices. Record both directions when using an agent.

| Interaction | Complete before configuration |
|---|---|
| Person → agent | <initiator, task, permitted sources, expected result and how to check it> |
| Agent → person | <trigger, evidence, authorized recipient, decision requested and action on hold> |
| Response and closure | <approve, correct or reject, revalidate, record and resume>. Without a response, keep the action paused and notify <owner>. |

**Synthetic example.** A coordinator requests a draft dispatch. A rule detects two destinations. The agent presents both references and asks for confirmation. The coordinator corrects the destination and the system validates it again. Preparing the draft does not authorize sending it.

## 3. Install and verify before training

Directio configures the solution with the client's technical owner. Use a test deployment with synthetic data while permissions are pending. Evaluate local, internal, external or hybrid environments against applicable data policies and permissions.

- [ ] Record version, environment, data class and flow, role permissions, logs, retention and approvals. Block any connection that lacks authorization.
- [ ] Test a normal case, an exception and denied access under the intended role. Record expected and observed results and evidence for each. Verify failures do not trigger external actions.
- [ ] Test manual fallback and rollback. Record support, maintenance owner and incident channel.
- [ ] The owner confirms the task works in the specified environment. Record name, date, version and evidence. Directio fixes and retests failed controls before training.

Status: <pending / ready for synthetic practice / approved for operations>. Practice grants neither real data access nor production authorization. Production requires human approval under kit and client rules.

## 4. Practice, measure and improve

With the tool available, use [adoption](adopcion.en.md) and [training](capacitacion-champions.en.md). The person runs a task, verifies a source, handles an exception and explains how to stop the process. Directio maintains the implementation. The team can explore other approved features without programming.

- Agreed cadence: <on site, remote or mixed>. One option is weekly on-site observation, building between visits and returning with an improvement to test.
- Comparison: <equivalent periods and volume, total time including rework, errors, exceptions and help needed>. Track installation and training separately. Never claim real savings from simulations.
- Owner decision: <continue, adjust or stop, evidence and date>. Next team question: <idea, owner and test>. Update the map and repeat checks before expanding.
