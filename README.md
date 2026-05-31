A simple AI-powered business assistant built in Python using the Groq API and Llama 3.3.
This project can write business emails, generate reports, summarize meetings, analyze data, and draft client communications using tool-calling workflows.

---

## Features

* Write professional business emails
* Generate structured business reports
* Summarize meeting notes
* Analyze sales or revenue data
* Draft client proposals and follow-ups
* Uses callable tools for calculations and data analysis
* Includes fallback handling for tool-calling errors

---

## Technologies Used

* Python
* Groq API
* Llama 3.3
* OpenAI-compatible SDK
* JSON
* Tool Calling


EMAIL WRITER EXAMPLE
==============================

assistant.write_email(
    purpose="Announce Q1 2026 revenue growth",
    recipient="stakeholders",
    tone="formal",
    research_topic="market trends 2026"
)


==============================
REPORT GENERATOR EXAMPLE
==============================

assistant.generate_report(
    report_type="sales",
    data={
        "Jan": 50000,
        "Feb": 65000,
        "Mar": 70000
    },
    period="Q1 2026"
)


==============================
MEETING SUMMARY EXAMPLE
==============================

assistant.summarize_meeting(
    notes="Q2 campaign approved. Budget $50k. Launch in June.",
    date="May 3, 2026",
    attendees=["Sarah", "Ahmed"]
)


==============================
DATA ANALYSIS EXAMPLE
==============================

assistant.analyze_business_data(
    query="Analyze monthly growth trend",
    data=[50000, 55000, 60000, 65000, 70000]
)


==============================
CLIENT COMMUNICATION EXAMPLE
==============================

assistant.draft_client_communication(
    comm_type="proposal",
    client_name="ABC Technologies",
    context="Website redesign project with 3 month timeline",
    tone="professional"
)
```

