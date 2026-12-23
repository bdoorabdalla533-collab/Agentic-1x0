
## User Prompt Template

USER_PROMPT_TEMPLATE contains a {candidate_profile} placeholder that the script fills with a candidate's data, while USER_PROMPT in article.py was a fixed request. This lets us reuse the same instructions for many candidates without rewriting the prompt each time.