.. _chapter-core-challenges:

RA Core Challenges
==================

Accountability: Evidence About Who Answers for the Agent
--------------------------------------------------------

Remote attestation can establish what an agent is, or was, at a point in
time: which model, code, tools, configuration and context it was running.
It does not, by itself, establish who answers for what the agent did. For a
Relying Party deciding whether to accept an agent's action, these are two
different questions, and the second one is where current attestation
practice is thinnest.

An agent acts under delegated authority. Someone commissioned it, settled
the actions it is authorised to take and the limits on those actions, and
remains answerable when it acts outside them. If none of that is visible to
the Relying Party, an Attestation Result that appraises as acceptable
still only covers the integrity of a system whose mandate, oversight and
answerability are unknown. The challenge for this
Working Group is to identify which accountability
arrangements can themselves be evidenced, so that a Verifier or Relying Party can
appraise them alongside Evidence about the technical state of
the agent, rather than taking them on trust.

Candidate accountability properties for attestation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The following properties are drawn from governance work on agentic AI in
enterprise and city settings, and are offered as candidates for the
"what to attest" discussion in Chapter 04. Each is an arrangement whose
existence and current state can in principle be evidenced, not a policy
position.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Property
     - What a Verifier could appraise, or a Relying Party could check
   * - Delegated-action schedule
     - The set of actions the agent is authorised to take, and the limits
       on that authority, settled when the agent was commissioned. Behaviour
       outside the schedule is then detectable as a mismatch, not merely
       undesirable.
   * - Agent credential
     - A credential identifying the agent, its operator, and the authority
       under which it acts, so Evidence can be bound to an accountable
       operator and not only to a workload.
   * - Decision records
     - A record of the agent's consequential decisions, sufficient to
       reconstruct what was decided, by which agent, under which authority,
       and on what inputs. Attestation of the record-keeping mechanism, and
       of record integrity, is what makes later review possible.
   * - Accountable official
     - A named person who is answerable for the agent's actions within a
       defined scope, identifiable from a register of AI systems.
   * - Human oversight and suspension
     - Arrangements under which a person can monitor the agent, intervene,
       and suspend its operation without depending on the agent itself to
       permit the intervention, and evidence that the suspension route works.
   * - Material-change re-evaluation
     - Re-evaluation when the agent, its model or tools, its data, or its
       authorised actions change materially, so an Attestation Result does
       not outlive the conditions it was appraised under.

Why this is an attestation challenge, not only a governance one
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Three of the properties above interact directly with the core attestation
questions of this document. First, freshness: a material change, such as a
supplier substituting a model or tool, can leave every technical
measurement valid while changing what the agent is. Triggers for
generating fresh Evidence that are keyed only to load time or elapsed
time will miss this; triggers keyed to changes in the delegated-action
schedule and in the agent's composition would not. Second, appraisal: Reference Values today describe intended
technical parts. Extending appraisal to the schedule, the credential and
the decision-record mechanism would let a Verifier check that the agent
that was measured is the agent that was authorised. Third, enforcement:
an Attestation Result is one input to enforcement, and enforcement needs
somewhere to go. A named accountable official and a working suspension
route are what turn an Attestation Result that does not meet the Relying
Party's policy, or stale Evidence, into an action someone owns.

This section does not propose governance policy, which is outside the WG1
charter. It proposes that accountability arrangements be treated as
properties for which Evidence can be generated and appraised, in the same
way as the technical parts of an agent, and that Deliverable 2 consider
requirements for such Evidence. The candidate terms used here (delegated-action
schedule, decision record, accountable official, material change) are
proposed for the FG-TIDA terminology work in WG0, and the same properties
are under discussion in WG2 as candidate properties for attestation
Evidence (fg-tida-wg2/wg2-ibea-charter issue #12).

.. note::

   *[Author: Eshaan Jain, Independent Researcher. Sources: E. Jain,
   "Procurement and commissioning of agentic AI in city DPI: governance
   safeguards for the DPI lifecycle", U4SSC WG1 contribution DOC010,
   November 2026; A. Chaudhary and E. Jain, "CAIRA: Governance-First
   Reference Architecture Toward Trustworthy Agentic AI in Enterprise CRM",
   BCS SGAI-26, Springer LNCS 17245, 2026; candidate terms proposed to
   FG-TIDA WG0, December 2026.]*
