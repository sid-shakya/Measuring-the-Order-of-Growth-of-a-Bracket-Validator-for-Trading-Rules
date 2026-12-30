# Measuring the Order of Growth of a Bracket Validator for Trading Rules

## Objective
This project builds a validator that checks whether the brackets in a trading rule are balanced before the rule is allowed to run. Trading rules often contain nested conditions, and AI models increasingly write them, so a broken rule could cause a bad trade or a crash. The validator uses a Stack to match each closing bracket with its opening bracket, and I timed it on rules of increasing length to measure how its running time grows. The results showed linear growth, or O(N), which means the validator scales predictably as rules get longer.

## Skills Learned
- Using a Stack to match opening and closing brackets in a string
- Reusing a DynamicCapacityStack from an earlier assignment without changing its code
- Measuring the running time of an algorithm across increasing input sizes
- Reading a timing table with minimum, maximum, mean, and confidence interval values
- Using an R^2 value and a trendline to judge how close the growth is to a straight line
- Explaining why two O(N) algorithms can run at very different speeds

## Tools Used
- Python 3.13.14
- IDLE, used to run the experiment and view the timing table
- Microsoft Excel, used to build the graph and trendline
- Claude and ChatGPT, used for brainstorming, expanding code, and fixing syntax and spelling errors, with my own review of every change

## Steps

### Part 1: Program Requirements
Trading firms test automated rules before using them with real money. These rules use nested conditions, such as "IF price is above 50-day average, AND IF the RSI drops below 30, THEN increase portion size." I built a program called TradeRuleBracketValidator. It scans a rule string and confirms that every opening bracket has a matching closing bracket in the correct order. If the brackets are not balanced, the program stops the rule before it reaches the trading engine.

### Part 2: Relevance to AI for Financial Investment
AI models are increasingly writing trading rules, and they do not always produce correctly formed brackets, especially in long or deeply nested rules. A validator acts as a safety check between the AI's output and the live trading engine. A single misread rule can lose a large amount of money in seconds, and many automated systems run without a person watching every decision.

### Part 3: Implementation
The validator is in bracket_validator.py, inside a function called is_balanced(rule). The function creates a DynamicCapacityStack and reads the rule one character at a time. It pushes each opening bracket onto the Stack. When it finds a closing bracket, it returns False if the Stack is empty, since nothing is left to match. Otherwise, it pops the most recent opening bracket. After the loop, the rule is balanced only if the Stack is empty.

To measure growth, I wrote bracket_growth_analysis.py, which I adapted from my SumNTimeAnalysis.py file in M03-51. It reuses my Stopwatch and TimeAnalysis classes without changes. A helper called make_test_rule() builds a balanced rule of any length, such as a long string of nested parentheses.

### Part 4: Experiment Execution
I ran the validator on rule lengths from 100,000 to 1,000,000 characters, increasing by 100,000 each time. Each size had 41 trials, which was the trial count that worked best in my M03-51 experiment. The results are below.

| Rule Length | Trials | Min (ms) | Max (ms) | Mean (ms) | 95% Confidence Interval |
| --- | --- | --- | --- | --- | --- |
| 100,000 | 41 | 17 | 19 | 17.7 | (17.5, 17.9) |
| 200,000 | 41 | 35 | 36 | 35.2 | (35.0, 35.4) |
| 300,000 | 41 | 55 | 57 | 55.6 | (55.4, 55.8) |
| 400,000 | 41 | 70 | 76 | 70.8 | (70.3, 71.3) |
| 500,000 | 41 | 85 | 87 | 85.5 | (85.1, 85.8) |
| 600,000 | 41 | 112 | 178 | 117.4 | (110.8, 124.0) |
| 700,000 | 41 | 127 | 138 | 128.6 | (127.7, 129.5) |
| 800,000 | 41 | 142 | 150 | 144.0 | (143.2, 144.8) |
| 900,000 | 41 | 156 | 162 | 158.3 | (157.6, 159.0) |
| 1,000,000 | 41 | 171 | 179 | 173.7 | (172.8, 174.6) |

![Ref 1: IDLE Shell output from running bracket_growth_analysis.py, showing the TradeRuleBracketValidator header and the timing table for rule lengths from 100000 to 1000000.](images/ref1.png)
*Ref 1: IDLE Shell output from running bracket_growth_analysis.py, showing the TradeRuleBracketValidator header and the timing table for rule lengths from 100000 to 1000000.*

### Part 5: Order of Growth Computation
My graph shows linear growth, or O(N). The algorithm scans the rule once and does one push or one pop for each bracket, so the total work should increase in step with the rule length. When the rule length went from 100,000 to 1,000,000, the mean time went from 17.7 ms to 173.7 ms, about 9.8 times larger, which is close to the 10 times increase in length. When the length doubled from 100,000 to 200,000, the mean went from 17.7 ms to 35.2 ms, almost exactly double. The trendline has an R^2 of 0.9937, which is close to a straight line but not as tight as my sum of N result.

The 600,000 row has a maximum of 178 ms, while every other size stayed within a few milliseconds of its mean. That spike widened its confidence interval to (110.8, 124.0). It looks like the same kind of background interruption I saw in my M03-51 experiment, not a change in the algorithm.

### Part 6: Comparison with the Sum of N Numbers
Both experiments were linear. The sum of N experiment had an R^2 of 0.9999, and the bracket validator had an R^2 of 0.9937. The actual speed per item is very different, though. The sum of N algorithm took about 37.3 ms per million numbers, while the bracket validator took about 176.5 ms per million characters, almost five times slower per item. Each push and pop call checks whether the Stack is full and goes through a full Python function call, which adds overhead that a simple total += 1 loop does not have. O(N) describes the shape of growth, not the actual speed, so two linear algorithms can run at very different speeds.

### Part 7: Reflection
This assignment showed me that a linear Big-O result does not mean two programs run at the same speed. I also learned that a single outlier can widen a confidence interval even when the rest of the data is tight. I used AI to brainstorm, expand my code, and fix errors. I ran the experiment, took the screenshots, built the graph and trendline in Excel, and wrote the reflections using my own results.
