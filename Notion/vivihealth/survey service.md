```Mermaid
---
title: survey and answer
---
erDiagram
q[questionnaire] {
 long id
 string name
 string xml_file
}
qi[questionnaire_intance] {
	long id
	long questionnaire_id
	string fb_user_id
	string status
	int pre_calculated_value
}
q ||--o{ qi : create
```