# JE-P3 — Initial Data Dictionary

This is a conceptual schema baseline. Final types, keys, retention and relationships must be approved during technical design.

| Entity | Key fields | Notes |
|---|---|---|
| Region | region_id, official_code, level, parent_id, geometry_ref, source_date | Use authoritative administrative codes and boundary source |
| Village | village_id, official_code, name, district_id, coordinate_ref | Avoid duplicate or unofficial names as keys |
| Producer | producer_id, organization_id, consent_ref, verification_status | Personal data restricted; commercial eligibility never uses political affiliation |
| Cooperative | coop_id, legal_name, registration_ref, authority_scope | Verify legal identity and authority to aggregate |
| Commodity | commodity_id, taxonomy_code, local_name, scientific_name, unit | Controlled taxonomy and units |
| ProductSpecification | spec_id, commodity_id, product_form, grade, version, destination | Buyer/standard-specific versioning |
| VillageCommodityProfile | profile_id, village_id, commodity_id, season_id, estimated_volume, available_volume, confidence, status | Many-to-many relation |
| ProductionEvidence | evidence_id, profile_id, source_type, source_date, verifier_id, file_ref, status | Evidence provenance |
| HarvestSeason | season_id, profile_id, start_date, end_date, expected_pattern | Seasonal estimates and actual data separate |
| SupplyLot | lot_id, profile_id, owner_id, quantity, unit, production_date, quality_status | Lot identity through aggregation |
| QualityAssessment | assessment_id, lot_id, spec_version, sample_ref, method, result, reviewer | Store lab/inspection source |
| Buyer | buyer_id, legal_name, country, verification_status | Restricted commercial contact data |
| BuyerRequirement | requirement_id, buyer_id, commodity_id, spec_id, MOQ, delivery_window, destination | Version and expiry |
| RFQ | rfq_id, requirement_id, issue_date, close_date, status | Track buyer demand evidence |
| Offer | offer_id, rfq_id, seller_id, price, currency, quantity, validity | Commercially confidential |
| Contract | contract_id, buyer_id, seller_id, offer_id, terms_ref, status | Authorized signed record |
| Aggregation | aggregation_id, source_lot_ids, target_lot_id, facility_id, reconciliation_ref | Do not lose source lineage |
| Shipment | shipment_id, contract_id, lot_ids, route, carrier, milestones | Sensitive operational data |
| ComplianceRequirement | compliance_id, product, HS_code, destination, effective_date, source_url, reviewer | Versioned by date and market |
| ZoneAssessment | assessment_id, region_id, commodity_id, destination, rubric_version, scores, confidence, decision | Preserve historical versions |
| Settlement | settlement_id, contract_id, gross, deductions, allocations, currency, paid_at | Separate payable and platform fee |
| AuditEvent | event_id, actor, action, entity_type, entity_id, timestamp, correlation_id | Exclude secrets and unnecessary payloads |

## Data quality rules

1. Every material value has unit, period, source and freshness date.
2. Estimated and verified values are stored separately.
3. Available supply is not the same as total production.
4. Every lot has traceability to source producer(s) and aggregation events.
5. Compliance requirements carry effective dates and source links.
6. No political-membership attribute is allowed in commercial ranking or EOZ scoring.
7. Access is scoped by organization, commercial relationship and legitimate operational need.
