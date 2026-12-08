# Eliya Babu Yallamelli | Engineering portfolio

Software engineering and applied AI · Liverpool, UK · MSc Data Science and Artificial Intelligence (Merit), University of Liverpool

[Open the portfolio website](https://eliyababu7.github.io/portfolio/) · [Try EnquiryGuard](https://eliyababu7.github.io/enquiryguard/) · [LinkedIn](https://uk.linkedin.com/in/eliya-babu-yallamelli-705297137)

## Selected projects

| Project | Engineering question | Evidence |
|---|---|---|
| **EnquiryGuard** | When should an FAQ assistant decline to answer, and how should it preserve an enquiry? | [Live demo](https://eliyababu7.github.io/enquiryguard/) · [Python and SQLite benchmark](https://github.com/Eliyababu7/enquiryguard) · [Per-case results](https://github.com/Eliyababu7/enquiryguard/blob/main/evaluation.json) |
| **CaloriBite** | How can a nutrition diary stay usable offline without mixing up accounts or concurrent edits? | [Code and setup](https://github.com/Eliyababu7/caloribite) · [Merged sync change](https://github.com/Eliyababu7/caloribite/pull/5) |
| **Financial document assistant** | Why does a high keyword match still fall short of evidence? | [Worked example with public SEC material](https://github.com/Eliyababu7/financial-chat-assistant/blob/main/README.md#worked-example) |

### Start here: EnquiryGuard in one minute

1. Choose **Website redesign** for a cited answer.
2. Choose **Refund question** or **Source unavailable** to see why the assistant abstains.
3. Save a handoff and refresh. The demo queue persists in that browser; it does not notify anyone.

The separate Python benchmark reduced unsupported answers from 10 to 0 while retaining all 10 correct answers on 30 fictional cases. Those figures are synthetic, not production accuracy. The CaloriBite PR records 499 passing project tests across six suites; optional backup rolls out separately and is disabled by default.

## Run this portfolio locally

Run `python3 -m http.server 8000` in the repository root and open `http://localhost:8000`. The page uses HTML, CSS and an inline SVG, with no build step or runtime dependencies. The linked projects have their own setup instructions.
