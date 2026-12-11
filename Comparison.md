# Week 4: XML vs JSON comparison

Team members: Phu Pwint Pyae Pyae Khing - 6815004 ,Nan Shin Thant Phyu Sin - 6732053 

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: <patient id="P-101" status="critical">
- JSON: "id": "P-101",
        "status": "critical",

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: 
<allergies>
      <allergy>penicillin</allergy>
      <allergy>latex</allergy>
    </allergies>
- JSON: "allergies": ["penicillin", "latex"]

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: 944 characters
- patients.json minified: 579 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

Indented JSON file has extra spaces, indentation and line breaks to make it easier to read. A web API usually sends minifed JSON because it reduced the amount of data transferred while keeping the same information.

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

Jason can use the ampersand "&" directly without writing "&amp;" Double quotation mrks, backslashes and control characters such as newlines and tabs must be escaped inside JSON strings.

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| --- | --- | --- |
|Nan Shin Thant Phyu Sin | 'clinic.patients[0].contact. PreferredLanguage' | '"Thai"'|
|Phu Pwint Pyae Pyae Khing | 'clinic.patients[1].contact. PreferredLanguage' | '"English"'|
| ___ | ___ | ___ |
## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

We would choose JSON format for modern web APIs, mobile apps, etc. because it is lightweight, easy to read, easy to use ith JavaScript. We would use XML for structured documents and systems that require schemas, namespaces, and XML-based healthcare standards.