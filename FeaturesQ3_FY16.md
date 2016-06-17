# Which are the next priority features?
## 1 - Positional parsing.
  Let's see. Is it the same as Fixed-width parsing, right? For example, given the following input line:

    012345678901234567
    ID002John Doe   31

The data items could be as:

ID/string/5 = [ID002]

Name/string/10 =[John Doe  ]

Age/int/3 = [31]

