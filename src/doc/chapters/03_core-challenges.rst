
.. _chapter-core-challenges:

RA Core Challenges
==================

.. note::

   *[Author: introduce and describe the core challenges of remote attestation
   for AI agents.]*

   Models served by a third party
------------------------------

Many agents call a model that another company serves through an API. The
agent's operator can arrange Evidence about its own code, configuration,
prompts and tools. It usually cannot do the same for the model, because no
Attesting Environment that it controls can collect Claims about what the
provider runs. The agent can report the model name it requested and the name
the API returned. Neither is Evidence of which model produced the response.

This has two consequences:

- **A change can go unnoticed.** Fresh Evidence from the agent's own
  environment can still be appraised as acceptable after the provider has
  updated or replaced the model. A trigger that depends on knowing about the
  change does not fire.
- **Agreement is not coverage.** The agent's manifest and its logs can agree
  on the model name, and neither can show a change on the provider's side.

If the provider's service acts as an Attester, and its Evidence covers the
served model, that Evidence can be appraised together with that of the agent,
similar to a composite device (RFC 9334, Section 3.3). Otherwise, the
Attestation Result should say that the served model was not covered. What
follows depends on the Relying Party's policy. If the policy requires Evidence
that the model is unchanged, the outcome is indeterminate, not a pass. If the
policy accepts the exposure, the decision record should say so, and should not
be read as evidence that the model is unchanged.

Other information can help without closing this gap. A provider can sign a
statement of the model and version behind each response. This is a signed
assertion, not Evidence: it makes the provider accountable for the claim, but
still rests on its word. An independent party can also test the agent as
deployed and record the result. This shows how the agent behaved when it was
tested, so the record needs a date and the configuration tested.

.. note::

   *[Author: Francesco Marinoni Moretto, independent researcher. Related
   FG-TIDA work: WG0 use case #5 (silent model substitution by an
   intermediary); WG0 use case #33 (upstream model update) and the comment by
   Venkata Ramanaiah Chintha on hosted models; pull requests #2 (indeterminate
   outcome, disclosing coverage) and #7 (a supplier substituting a model);
   WG2 issue #29 (FX-004; case 6 agreed in the discussion, not yet added). The
   distinction between agreement and coverage follows Xinghua Zhao's comment on
   that issue, to which Islam Gouda also contributed.]*
