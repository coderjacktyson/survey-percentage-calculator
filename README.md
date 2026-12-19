# Survey Percentage Calculator

A survey percentage turns raw response counts into a share that people can compare at a glance. If 340 people chose one answer out of 500 completed responses, the count alone is useful, but 68% immediately shows the strength of that choice. This repository explains the calculation, gives worked examples, and includes a simple calculator built with HTML, CSS and JavaScript. For a quick result without opening the code, use this [survey percentage calculator](https://percentagedecreasecalculator.com/survey-percentage-calculator/) and enter the responses for one option together with the total number of responses.

## What is a survey percentage?

A survey percentage is the proportion of respondents who selected a particular answer, expressed out of one hundred. Researchers, teachers, product teams, charities and community groups use it to summarise questionnaires, customer feedback, staff polls, classroom votes and market research. Percentages make results easier to compare when sample sizes differ. For example, 68 out of 100 and 340 out of 500 both represent 68%, even though the second survey collected five times as many answers. A percentage should still be reported beside the original counts and sample size, because those figures show how much evidence sits behind the result. A share based on ten people is far less stable than the same share based on ten thousand people.

## Survey percentage formula

The formula is:

**Survey percentage = responses for an option / total responses x 100**

First, count how many respondents selected the option you are studying. Next, count every valid response included in the base for that question. Divide the option count by the total, then multiply the decimal by 100 to convert it into a percentage. The option count can never normally exceed the total when each person gives one answer. If a question allowed multiple selections, percentages for different options may add up to more than 100%, so the reporting method must be explained clearly.

## Worked examples

### Example 1: 340 out of 500 responses

Suppose 340 of 500 respondents said they were satisfied with a service. Divide 340 by 500 to get 0.68. Multiply 0.68 by 100, giving **68%**. The remaining 160 respondents represent 32%, and 68% plus 32% equals the complete 100% base.

### Example 2: 45 out of 180 responses

If 45 of 180 students chose a particular club, calculate 45 / 180 = 0.25. Multiplying by 100 gives **25%**, or one quarter of the students surveyed.

### Example 3: 97 out of 240 responses

When 97 of 240 customers prefer a new design, 97 / 240 = 0.404166..., which is **40.42%** when rounded to two decimal places. For a public summary, 40.4% or about 40% may be easier to read, while the exact counts should remain available for checking.

## How to use the calculator

Open `index.html` in a browser. Enter the number of responses for the selected option in the first field and the total number of valid responses in the second field. Select the calculate button and the page displays the percentage, rounded to two decimal places. Check that both figures relate to the same question and the same group of respondents. If some people skipped the question, decide whether they belong in the denominator and state that choice in your report. Use whole numbers for people, because a respondent cannot normally be split into fractions.

## Common mistakes

The most common error is using the wrong denominator. The total should be the number of valid answers to that question, not automatically the number of people invited to take part. Another mistake is mixing bases: for instance, dividing responses from one age group by responses from every age group. Rounding too early can also create totals of 99% or 101% across categories; this is usually a presentation effect rather than an arithmetic error. Do not describe a percentage as a percentage-point change. A rise from 60% to 68% is eight percentage points, although it is a 13.33% relative increase. Finally, avoid presenting a small sample as though it were precise. Always show the sample size.

## Frequently asked questions

### How do I calculate the percentage of survey respondents?

Divide the number who chose the option by the total valid responses, then multiply by 100. For example, 340 / 500 x 100 = 68%.

### Should skipped answers be included in the total?

It depends on what you want to measure. Exclude skips when reporting the share among people who answered. Include them only when the base is everyone surveyed, and label the result accordingly.

### Why do my survey percentages total more than 100%?

This often happens with multiple-choice questions where respondents could select several options. It can also result from rounding each category separately. Check the question type before changing the figures.

### How many decimal places should I show?

Whole percentages suit most summaries. One or two decimal places help when categories are close, samples are large, or another person needs to reproduce the calculation exactly.

### Can a survey percentage be greater than 100%?

For a single-answer question, no: one option cannot contain more respondents than the total base. A result above 100% signals a wrong denominator, duplicated records or a multiple-selection question.

## About this project

This small project demonstrates accessible form labels, basic input validation and a transparent percentage calculation in plain JavaScript. It needs no build step or external library. Open the HTML file, try the examples above, and adapt the wording for your own questionnaire reporting.
