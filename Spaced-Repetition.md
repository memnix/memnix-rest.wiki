# Spaced Repetition

Spaced repetition is a learning technique that incorporates increasing intervals of time between subsequent review of previously learned material.

## How does it work ?

The spaced repetition algorithm is based on the [forgetting curve](https://en.wikipedia.org/wiki/Forgetting_curve) and the [spacing effect](https://en.wikipedia.org/wiki/Spacing_effect). The forgetting curve describes the rate at which we forget information over time. The spacing effect describes the fact that we remember information better when we review it at increasing intervals of time.

The spaced repetition algorithm uses these two principles to schedule the best time for you to review the cards you have created. The algorithm calculates the optimal time for you to review a card based on the difficulty of the card and your performance on previous reviews.

## Algorithm

The spaced repetition algorithm is based on the [SuperMemo 2 algorithm](https://www.supermemo.com/en/archives1990-2015/english/ol/sm2). The algorithm uses the following parameters to calculate the optimal time for you to review a card:

- `EF` (easiness factor): the easiness factor is a value between 1.3 and 2.5 that represents the difficulty of the card. The easiness factor is used to calculate the interval between reviews.
- `I` (interval): the interval is the time between reviews. The interval is calculated based on the easiness factor and the quality of your performance on the previous review.
- `Q` (quality of performance): the quality of performance is a value between 0 and 5 that represents how well you remembered the card on the previous review. The quality of performance is used to calculate the new easiness factor and the new interval.
- `n` (number of reviews): the number of reviews is the number of times you have reviewed the card. The number of reviews is used to calculate the new easiness factor and the new interval.

The algorithm works as follows:

- The default easiness factor is set to 2.5
- The default interval is set to 0 days
- The default quality of performance is set to 0
- The default number of reviews is set to 0

When you review a card, you provide a quality of performance between 0 and 5. The algorithm uses this value to calculate the new easiness factor and the new interval. The new easiness factor and the new interval are then used to schedule the next review of the card.

The algorithm uses the following formula to calculate the new easiness factor:

```plaintext
EF' = EF + (0.1 - (5 - Q) * (0.08 + (5 - Q) * 0.02))
```

The algorithm uses the following formula to calculate the new interval:

If `n = 0`:

```plaintext
I' = 1 
```

If `n = 1` or `n = 2`:

```plaintext
I' = 2
```

If `n > 2`:

```plaintext
I' = (I * EF*0.75) + 1'
```

## Active and Passive Recall

To improve the way learning is done, the algorithm suggests to use both active and passive recall. Active recall is the process of actively trying to remember the information without any hints. Passive recall is the process of reviewing the information with hints or cues.
The easiest way to use passive recall is to use MCQs (Multiple Choice Questions) to review the information or Hints to help you remember the information.

As an improvement, the algorithm suggests to use passive recall first to ensure that you understand the information and then use active recall to test your memory. This way, you can reinforce the information in your memory and improve your retention.

Some algorithms tweak is to use MCQ using the following conditions:

- EF is less than 1.7 (hard card)
- The number of reviews is less than 2 (new card)
- EF is between 1.7 and 2.1 and the number of reviews is between 2 and 4 (medium card)
  
This parameter can be adjusted based on the user's performance and the difficulty of the cards. The goal is to find the optimal conditions to review the cards and improve the retention of the information.

## Conclusion

The spaced repetition algorithm is a powerful tool to improve your memory and retention of information. By using the algorithm, you can schedule the best time to review the cards you have created and improve your learning process. The algorithm is based on the forgetting curve and the spacing effect and uses the easiness factor, the interval, the quality of performance, and the number of reviews to calculate the optimal time for you to review a card.

## Other Resources

- [SuperMemo 2 algorithm](https://www.supermemo.com/en/archives1990-2015/english/ol/sm2)
- [Open Spaced Repetition](https://github.com/open-spaced-repetition)
- [Leitner System](https://en.wikipedia.org/wiki/Leitner_system)
- [Duolingo Paper](https://research.duolingo.com/papers/settles.acl16.pdf)
- [Anki subreddit](https://www.reddit.com/r/Anki/comments/17u01ge/spaced_repetition_algorithm_a_threeday_journey/)
- [Anki wiki](https://faqs.ankiweb.net/what-spaced-repetition-algorithm.html)
