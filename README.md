## tiger_woods_deep_learning_project

# Dataset: The data comes from the paper "Dataset of Two Decades of Tiger Woods Press Conferences and Tournament Performance" (Pastoriza & Warin, 2022) and was downloaded from the authors' GitHub repository. It has 1,284 rows covering Tiger Woods' PGA Tour events from 1996 to 2020. Each row is one round of one tournament and includes:

# Text: the transcript of Tiger's press conference after the round.
# Performance: round score, leaderboard position, birdies and other stats.
# Context: whether the event was a major, his world ranking, injury and 'personal issue' flags, and sentiment scores calculated by the authors.

# The newer files in the repository have an empty transcript column, so this project uses the older file (tiger_woods_sentiment.RDS), which is the only one with the interview text.

# Domain: Sports analytics and natural language processing (NLP). Sports analytics usually relies only on numbers; this project tests whether an athlete's words add useful information.

# Problem: Can what Tiger says in the middle of a tournament predict whether he will finish in the top 10? His answers may show confidence, frustration or physical problems that the stats do not capture. This could help broadcasters, analysts, and sports forecasters decide who is likely to contend.

# Prediction task: Binary classification. The input is the interview text after round 1, 2 or 3 of a tournament. The label is 1 if Tiger finishes the tournament in 10th place or better, and 0 otherwise (a missed cut counts as 0). This gives 380 interviews, 55% of which were followed by a top-10 finish.

# Interviews given after a tournament's final round are excluded on purpose. By then his finishing position is already known, so including them would leak the answer. The final position and the last round of each tournament are calculated from all rows, including rounds without a transcript, so every label reflects his true result.
