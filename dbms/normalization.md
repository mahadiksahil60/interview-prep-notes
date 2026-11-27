**Types of Normalization for a clean DB Schema**
---


**1NF Normalization**

Rules:

1. Each cell must contain only one value. Example. a column phone number should not store multiple phone numbers. 
Create a seperate table to store phone numbers. 
2. Each row must be unique.
3. Each column name should be unique 

**2NF Normalization**

Rules: 

1. Should be 1NF Normalized
2. Every non key attribute (ordinary columns) must dependent upon the entire candidate key and not just a part of it. 
3. For Example, If there is a table 

Student ID | Course ID | Course Name | Course Duration 

Now, in this table the candidate key is the combination of student_id and course_id, however, the course name and course duration only depends upon course id. So its a partial dependency so we need to remove it. 

**NOTES**

- Does not remove redundancy completly.
- Mainly relevant to composite keys.

**3NF Normalization**

Rules:

1. Should be 1NF and 2NF compatible 
2. Need to remove ***transitive dependency*** in order to eliminate update anomaly.
3. No non key attribute must depend upon another non key attribute in a relation. It should only depend upon **candidate** key.

Example

CAND_NO | CAND_NAME | CAND_STATE | CAND_COUNTRY | CAND_AGE

Non in here,

CAND_NO --> CAND_STATE

but

CAND_STATE --> CAND_COUNTRY

This is a transitive dependency

Problem arise if the country changes for a particular state we need to update or delete from all those duplicate places to solve this

We Split the relation into two parts

Original Candidate table

CAND_NO | CAND_NAME | CAND_STATE | CAND_AGE

State Country mapping seperate table: 

CAND_STATE | CAND_COUNTRY

In this way we dont have to update the country everywhere in the relation. This is called 3NF Normalization where main goal is to remove transitive dependency.