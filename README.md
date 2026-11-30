# Hi, I'm Rachel Chen 👋

I'm a graduate student at **Carnegie Mellon University (Heinz College)**. I work on **data analytics** and **LLM applications**: I turn messy, free-text business data into structured results that people can check and trust.

I'm looking for **internships in data analytics, data science, or AI/LLM applications**.

## What I've built

**Freight Invoice Itemizer** · *client project with PPG* · Python, LLMs, evaluation  
An LLM tool that reads clerks' free-text notes about freight overcharges and splits each one into itemized charges, with a category, an amount, and the exact words each charge came from. If a row doesn't add up, the tool flags it and never edits an amount to force a match. On a 200-note benchmark it reached **95.9% agreement** with the reference labels.  
*My part:* I co-designed the system's structure with the team.

**Azure Estate & Ownership Prototype** · *capstone for WWF-US Data Solutions* · Python, Azure, Power BI  
A prototype that answers five questions about a cloud estate: what resources exist, who owns each one, which workload and environment it serves, where that information is missing or wrong, and what changed since the last snapshot. The results appear in Power BI as eight KPIs. All data in the project is synthetic.  
*My part:* I wrote the table and column data dictionary, built a tool that drafts ownership and environment reference files from a snapshot, automated rolling each month's dataset forward from the previous one, and hand-checked generated resources against the answer key.

**[Employee Training Management Database](https://github.com/rachelchen1209/Employee-Training-Management-Database)** · Oracle SQL  
A normalized six-table schema with full constraints and 12 analytical reports. The reports use window functions (`RANK`, `DENSE_RANK`, `NTILE`), hierarchical queries (`CONNECT BY`), and conditional aggregation to analyze training spend, performance, and the org chart.

**[Citation Support System](https://github.com/rachelchen1209/Citation-Support-System)** · Java  
An object-oriented console app for managing citation records. It has role-based users built with a factory pattern, plus search, sorting, reporting, and CSV persistence.

## Tools

**Data & analytics:** SQL (Oracle, MySQL), Python, Power BI, Excel  
**AI / LLM:** LLM extraction pipelines, prompt design, evaluation against labeled benchmarks  
**Engineering:** Java, Git, Docker, AWS, Terraform, Azure

## Contact

[LinkedIn](https://www.linkedin.com/in/rachelchen1209/) · [rachel881209@gmail.com](mailto:rachel881209@gmail.com)
