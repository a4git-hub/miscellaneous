import pandas as pd
from pathlib import Path

rows = [
    {
        "project_id":"CA001","project_name":"McHenry Avenue Widening Project",
        "county":"Stanislaus","location":"McHenry Ave, Ladd/Patterson Rd to East River Rd",
        "project_type":"Road widening","length_miles":0.25,
        "lanes_added":"Two through lanes each direction; left-turn median lane",
        "ceqa_document":"Notice of Determination","ceqa_approval_date":"2020-10-XX",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2017082045",
        "source_url":"https://files.ceqanet.lci.ca.gov/229422-4/attachment/I4cUs_EZVJJbtTIZ1HuhKD9-6543JvEz2seXYi0BgJA0TNAChXPKOrJBAWs7GPiLF6yPqE8bdP2V4Nkp0"
    },
    {
        "project_id":"CA002","project_name":"Avenue 280 Widening Project",
        "county":"Tulare","location":"Avenue 280, Santa Fe St to Lovers Lane, Visalia",
        "project_type":"Road widening","length_miles":1.5,
        "lanes_added":"Widen 1.5-mile segment","ceqa_document":"Final EIR / NOD","ceqa_approval_date":"2021-06-24",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2008081126",
        "source_url":"https://files.ceqanet.lci.ca.gov/185957-7/attachment/TDrKL0PH1tM0jaVa4b53CEmn_qpfoo5q3bWs92-I9nVhqQhlUX59w9mkK9qn7e58s0R6PspUB6qsX1KO0"
    },
    {
        "project_id":"CA003","project_name":"Bridge Street Widening Project",
        "county":"Sutter","location":"Bridge St, Gray Ave to Cooper Ave, Yuba City",
        "project_type":"Road widening","length_miles":None,
        "lanes_added":"Widen to four lanes",
        "ceqa_document":"Notice of Determination","ceqa_approval_date":"2021-XX-XX",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2018122014",
        "source_url":"https://files.ceqanet.lci.ca.gov/230873-2/attachment/jS1-OspQLiV9Nx1ANNh0JslBYSwmCwXN5_BrO5virPJF5riyKI-8M3QtZ7ELDClPJb4sbn-W84EnsVLZ0"
    },
    {
        "project_id":"CA004","project_name":"State Route 74 Lower Ortega Highway Widening Project",
        "county":"Orange","location":"SR 74, PM 1.0 to PM 1.9",
        "project_type":"Highway widening","length_miles":0.9,
        "lanes_added":"Two lanes to four lanes",
        "ceqa_document":"EIR and Addenda / NOD","ceqa_approval_date":"2023-10-19",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2007071038",
        "source_url":"https://files.ceqanet.lci.ca.gov/178880-11/attachment/eLBDdHnaz_Y1bdUcaMQbdWzZlSUUcKr2Y3Djy4Tli1gFYhPnjXy3FMaQSZKgXxEIDOSqiffXibtl5vr0"
    },
    {
        "project_id":"CA005","project_name":"State Route 118 Widening Project",
        "county":"Ventura","location":"SR 118, Los Angeles Ave to 0.4 mi west of Tapo Canyon Rd; SR 23 segment",
        "project_type":"Highway widening","length_miles":None,
        "lanes_added":"1–2 additional lanes; median paving; 12 structures widened",
        "ceqa_document":"Mitigated Negative Declaration / NOD","ceqa_approval_date":"2019-01-15",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2017101053",
        "source_url":"https://ceqanet.lci.ca.gov/2017101053/3"
    },
    {
        "project_id":"CA006","project_name":"Road 108 Widening Project",
        "county":"Tulare","location":"Road 108 / Hillman St / Demaree Rd, Tulare to Visalia",
        "project_type":"Road widening","length_miles":4.75,
        "lanes_added":"2 to 6 lanes on one segment; 2 to 4 on another",
        "ceqa_document":"EIR / NOD","ceqa_approval_date":"2010-05-20",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2003041145",
        "source_url":"https://ceqanet.lci.ca.gov/2003041145/4"
    },
    {
        "project_id":"CA007","project_name":"Sierra College Boulevard Widening Project",
        "county":"Placer","location":"Sierra College Blvd, Rocklin/Loomis",
        "project_type":"Road widening","length_miles":None,
        "lanes_added":"North segment 2 to 4 lanes; median/shoulders/turn lanes",
        "ceqa_document":"Mitigated Negative Declaration / NOD","ceqa_approval_date":"2009-05-15",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2006122030",
        "source_url":"https://ceqanet.lci.ca.gov/2006122030/3"
    },
    {
        "project_id":"CA008","project_name":"Claribel Road Widening Project",
        "county":"Stanislaus","location":"Claribel Rd, Oakdale Rd to McHenry Ave",
        "project_type":"Road widening","length_miles":None,
        "lanes_added":"2 to 4 lanes; bike lanes; intersection improvements",
        "ceqa_document":"MND / NOD","ceqa_approval_date":"2012-07-17",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2012042026",
        "source_url":"https://ceqanet.lci.ca.gov/2012042026/2"
    },
    {
        "project_id":"CA009","project_name":"McCall Boulevard Road Widening Project (CIP 22-03)",
        "county":"Riverside","location":"McCall Blvd, Oak Hurst Ave to Menifee Rd",
        "project_type":"Road widening","length_miles":0.75,
        "lanes_added":"Two-lane segment to four lanes; one lane each direction",
        "ceqa_document":"Notice of Determination","ceqa_approval_date":"2024-05-14",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2024020079",
        "source_url":"https://ceqanet.lci.ca.gov/2024020079/2"
    },
    {
        "project_id":"CA010","project_name":"Roseville Parkway Widening Project",
        "county":"Placer","location":"Roseville Parkway, Pleasant Grove Blvd/Galleria Blvd area",
        "project_type":"Road widening","length_miles":1.5,
        "lanes_added":"3 to 4 lanes each direction",
        "ceqa_document":"MND / NOD","ceqa_approval_date":"2026-02-18",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2024030290",
        "source_url":"https://ceqanet.lci.ca.gov/2024030290/3"
    },
    {
        "project_id":"CA011","project_name":"Hueneme Road Widening Project",
        "county":"Ventura","location":"Hueneme Rd, Edison Dr to Rice Ave",
        "project_type":"Road widening","length_miles":1.93,
        "lanes_added":"2 to 4 lanes; buffered bike lanes; paved median; turn lanes",
        "ceqa_document":"Notice of Determination","ceqa_approval_date":"2026-01-07",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2023080368",
        "source_url":"https://ceqanet.lci.ca.gov/2023080368/4"
    },
    {
        "project_id":"CA012","project_name":"Temescal Canyon Road Widening Project – El Cerrito Segment",
        "county":"Riverside","location":"Temescal Canyon Rd, north of El Cerrito Rd to Tom Barnes St",
        "project_type":"Road widening","length_miles":None,
        "lanes_added":"2 to 4 lanes; two-way left-turn lane; sidewalks",
        "ceqa_document":"MND / NOD","ceqa_approval_date":"2025-11-20",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2025010686",
        "source_url":"https://ceqanet.lci.ca.gov/2025010686/2"
    },
    {
        "project_id":"CA013","project_name":"Cannon Street Widening Project",
        "county":"Orange","location":"Cannon St, north of Santiago Canyon Rd to Serrano Ave",
        "project_type":"Road widening / auxiliary lane","length_miles":None,
        "lanes_added":"Third northbound lane; pedestrian bridge",
        "ceqa_document":"Notice of Determination","ceqa_approval_date":"2025-07-01",
        "planned_cost":None,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"CEQA Notice of Determination, SCH 2024101389",
        "source_url":"https://ceqanet.lci.ca.gov/2024101389/2"
    },
    {
        "project_id":"CA014","project_name":"Vasco Road Widening",
        "county":"Alameda","location":"North Vasco Rd, Garaventa Ranch Rd to north of Dalton Ave",
        "project_type":"Road widening","length_miles":None,
        "lanes_added":"Northbound 1 to 2 lanes",
        "ceqa_document":"City project page","ceqa_approval_date":None,
        "planned_cost":4930000,"actual_cost":None,"planned_duration_months":None,
        "actual_duration_months":None,"schedule_overrun_months":None,
        "trees_removed":None,"traffic_before":None,"traffic_after":None,
        "source":"City of Livermore project page; design 80% complete; construction expected March 2027",
        "source_url":"https://www.livermoreca.gov/departments/community-development/engineering/captial-improvement-plan-projects/transportation-infrastructure-projects/vasco-road-widening"
    }
]
df = pd.DataFrame(rows)
out = Path("/mnt/data/CRID_v0_1_starter.csv")
df.to_csv(out, index=False)

# Also create a short data dictionary/readme.
readme = Path("/mnt/data/CRID_v0_1_README.txt")
readme.write_text(
"""CRID v0.1 — California Road Infrastructure Dataset (starter)

This is a research starter dataset, not yet a finished ML training dataset.
It contains 14 California roadway-widening/corridor projects identified from
public agency/CEQA sources.

Important:
- Blank cells mean the value has not yet been collected or was not available
  from the source reviewed.
- Do not treat missing values as zero.
- Each row includes a source field and source URL for provenance.
- The next collection pass should prioritize planned vs. actual schedule,
  planned vs. final cost, traffic before/after, and environmental/tree impacts.

Sources include California CEQA records and the City of Livermore's official
project page. Dates/descriptions should be independently verified before
publication.
"""
)
print(out)
print(df[["project_id","project_name","county","length_miles","planned_cost"]].to_string(index=False))
