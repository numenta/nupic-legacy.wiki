1. What is high order and variable order sequence memory, and why do we need it?  

2. Can the TP learn an arbitrary sequence of inputs? 

3. Once you've learned a sequence, how do you predict?

4. How long a sequence can you learn with an CLA sequence learner?  If you have 10,000 inputs into the SP, 500 columns, and a "reasonable" set of TP parameters (choose some), can you learn a sequence that is 1000 elements long? What about 100,000 elements long?

5. What is "bursting" and what does it accomplish?

6. What is the difference between one cell per column vs multiple cells per column (in terms of what sequences you can learn)? 

7. What would be the difference between enforcing one segment per cell vs allowing multiple segment per cell?

8. Suppose a temporal pooler has learned the following two sequences: ABCDE and ABCDF. You now present the sequence ABCD - what will be predicted next? What is the representation of the temporal pooler at this point in time? 

9. Suppose a temporal pooler has only learned the following two sequences: ABCDE and FGCDH. You now present the sequence FGCD - what will be predicted next?  Suppose you present the sequence CD - what will be predicted next? What is the representation of the temporal pooler at this point in time. 

10. How does online learning happen in the TP?

11. What are the disadvantages of the CLA temporal pooler?

12. How does the TP implementation described in the whitepaper differ from the implementation in NuPIC? (Hint: locate the Grok repo called “docs” and look in docs/Algorithms/CLA/Temporal Pooler Algorithm.docx)