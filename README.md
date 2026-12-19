# Council-Invoice-Review-Assistant-Vaibhav-Pant

1.Problem:
Manual invoice processing takes time and can cause errors in invoice number, dates, tax, and totals. My goals was to build a invoice a tool that extracts invoice information and helps council staff review errors before making a decision.

2.Question I asked and the answer, and question I'd still as
   * which invoice formats and fields are most commonly used?
   * what are the council's tax and validation rules?
   * How  should duplicate invoice and PO reference be checked?
   * which finance system should receive the exctracted  data?
   * which security and approval requirement apply?

3.Assumptions
   * Users review one invoice at a time.
   * PDF, JPG, PNG formats are supported.
   * Missing or incorrect information must be flagged.
   * Users can manually edit extracted details.
   * Final approval must always be done by a human .
   * No live council finance system is connected.

4.What I built and how to run it
  I built a Python and Stream lit application using OCR and rule base extraction.
  Features:
    * Upload PDF and image invoice.
    * Extract invoice details and line items.
    * Validate dates, totals and missing fields.
    * Allow manual corrections.
    * Export  reviewed information as JSON.
 Run locally:
    pip install -r requirements.txt
    streamlit run app.py

5.How I checked it works:
  I tested the application using synthetic invoice examples.
  Code:
   pytest -q

6. Results: 6 tests passed
   Tests cover field extraction, missing information, data validation and calculation mismatches.

7.How I used AI tools
  I used AI assistance for planning, code development, identifying edge case and documentation. The application uses OCR, regular  
  expressions and python validation rules rather than a generative AI  API.
  
8.Demo: <link to 3-5 minutes video>
  https://drive.google.com/file/d/1BeDv38pgof8-upgCdq-5kZVQH1ycLeny/view?usp=drive_link


    
    
    















   

     

    
     
    
