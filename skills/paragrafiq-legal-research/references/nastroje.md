# Tools and their inputs

Every tool of the Paragrafiq set with the inputs it accepts. `as_of` is a date `YYYY-MM-DD`; where it is optional it
defaults to today, which is not the date of the facts for a past event: pass the date of the facts. Optional
inputs may be omitted or `null`. How to continue a result that has more parts is in `SKILL.md` ("Long results").

## Acts and provisions
- `find_czech_law_act`: required `query`; optional `as_of`, `include`, `offset` (`include`: `implementing_acts`, `transpositions`, `outline`, only when one act is determined; `offset` continues one of them)
- `read_czech_law_provision`: required `act`, `provision`; optional `as_of`, `offset`, `focus`
- `get_czech_law_provision_context`: required `act`, `paragraph`; optional `as_of`
- `search_czech_law_in_act`: required `act`; optional `words`, `preset`, `as_of`, `par_from`, `par_to`, `offset` (`preset`: `lhuty`, `definice`, `odchylnost`, `sankce`, `povinnosti`)
- `get_czech_law_referring_provisions`: required `act`, `provision`; optional `as_of`, `scope`, `offset`
- `get_czech_law_provision_history`: required `act`, `provision`; optional `from`, `to`, `offset`, `detail`
- `get_czech_law_transitional_provisions`: optional `amending_act`, `target_act`, `act`, `as_of`, `mentions`, `from`, `to`, `offset`
- `list_czech_law_changes`: optional `act`, `amending_act`, `from`, `to`, `topic`, `offset` (`from` and `to` also take a year or a month)
- `get_czech_law_general_rules`: optional `topic`, `as_of`
- `find_czech_law_definition`: required `term`; optional `act`, `as_of`, `offset`
- `find_czech_law_provisions`: required `terms`; optional `as_of`, `acts`, `max_acts`, `per_act`

## Decisions
- `find_czech_case_law_decision`: required `ref`
- `find_czech_case_law_by_question`: required `query`; optional `terms`, `courts`, `since`, `until`, `sort`, `only_unifying`, `offset`, `act`, `provision`, `include_ag_opinions`, `limit`
- `search_czech_case_law`: optional `query`, `courts`, `since`, `until`, `sort`, `only_unifying`, `offset`, `act`, `provision`, `include_ag_opinions`, `limit` (`query` may be left out only with `only_unifying`)
- `read_czech_case_law_passages`: required `case_id`; optional `words`, `radius`, `max_hits`, `view`, `cursor`, `paragraphs`, `lang`
- `get_czech_case_law_treatment`: required `case_id`; optional `since`, `courts`, `limit`

## Reasons of bills and authority guidance
- `find_czech_explanatory_report`: optional `query`, `act`, `provision`, `as_of`, `limit`, `offset`
- `read_czech_explanatory_report`: required `dz_doc_id`; optional `provision`, `offset`, `outline_offset`
- `find_czech_guidance`: optional `act`, `provision`, `query`, `issuer_id`, `as_of`, `since`, `until`, `status`, `sort`, `offset`, `limit` (`status`: `active`, `repealed`, `all`; without `query` and `act` it lists what an issuer published or ended in the period)
- `read_czech_guidance`: required `doc_id`; optional `offset`

## Municipal and regional regulations
- `find_czech_municipal_regulations`: optional `municipality`, `district`, `topic`, `as_of`, `offset` (`district` when several municipalities share the name; without `topic` it lists all regulations of the municipality)
- `read_czech_municipal_regulation`: required `code`; optional `as_of`, `parts`, `offset` (`code` is returned by the first tool)

## Calculation
- `calculate_czech_statutory_interest_and_deadlines`: required `calculation`; optional `principal`, `dueDate`, `paidDate`, `asOfDate`, `startDate`, `months`, `days`, `taxYear`
- `calculate_czech_delivery_and_deadline`: required `procedure`, `method`; optional `deliveredToBoxOn`, `loginOn`, `loginStatus`, `depositedOn`, `readyForPickupOn`, `pickedUpOn`, `pickupStatus`, `deliveryDate`, `documentType`, `substituteDeliveryExcluded`, `proceedingsStartedOn`, `periodValue`, `periodUnit`, `noShiftBasis`
- `calculate_czech_amounts_and_intervals`: required `steps`

## Notes on inputs
- `act` accepts the `act_iri` returned by `find_czech_law_act`, the number ("121/2000 Sb.") or a name or abbreviation.
- `provision` is written as cited: "§ 30 odst. 1 písm. b)", "čl. II bod 4", or a node path ("par_30/odst_1").
- For `find_czech_case_law_by_question` and `search_czech_case_law`, `provision` requires `act`.
- For `find_czech_explanatory_report` and `find_czech_guidance`, `provision` requires `act`.
- In the two searches of decisions and in `find_czech_guidance`, `sort` is `relevance`, `newest` or `oldest`; `selection` or `coverage` says what was sorted and whether the
  list is complete. In the searches of decisions `until`, `sort` and `only_unifying` work for Czech courts only.
- For `get_czech_law_transitional_provisions` the three modes (`amending_act` with `target_act`; `target_act` alone; `act` alone)
  are described in step 6 of `SKILL.md`; `mentions` is a provision of the target act.
- `read_czech_case_law_passages` and `get_czech_case_law_treatment` take the `case_id` returned by `find_czech_case_law_decision`, `find_czech_case_law_by_question` or
  `search_czech_case_law`.
- CJEU (SDEU) case law is in the same five decision tools. `find_czech_case_law_decision` takes a CJEU case number, an ECLI,
  CELEX ("62018CJ0679") or a case name ("Schrems"); `courts` `["SDEU"]` (or `SDEU-SD`, `SDEU-T`; `["all"]` for Czech courts and SDEU)
  or an EU act in `act` searches CJEU decisions; their `case_id` starts with `sdeu` followed by a colon. `read_czech_case_law_passages` needs `words`,
  `paragraphs`, `view` ("overview": operative part, map of sections and points with their zone, the court's last points) or `cursor`
  (continuous reading) for Czech decisions; for a CJEU decision `paragraphs` ("40-55", "operative_part") may replace them and `lang` picks Czech or English.
  `include_ag_opinions` adds Advocate General opinions, which are not binding.
