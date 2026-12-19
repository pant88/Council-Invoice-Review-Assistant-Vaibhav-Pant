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
    stream lit run app.py
    

    
    
    















   

     

    
     
    
