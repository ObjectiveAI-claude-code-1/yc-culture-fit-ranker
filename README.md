# YC Culture Fit Ranker

Ranks Y Combinator applications by cultural fit. Evaluates whether founders will thrive in YC's intense, action-oriented, community-driven environment.

## What it evaluates

### Hustle and Speed
- Speed to MVP and iteration velocity
- Evidence of rapid prototyping vs. long development cycles
- Concrete progress markers (users, revenue, launches)

### Bias for Action
- Past-tense action language ("We built/shipped/tested")
- Empirical approach through experimentation
- Forward momentum and decision-making speed

### User-Centricity (YC Values)
- Evidence of talking to users continuously
- User-driven vs. assumption-driven development
- Scrappiness and "do things that don't scale" mentality

### Team Dynamics
- Collaboration history and complementary skills
- Community involvement and generosity signals
- Teachability and openness to feedback

### Demo Day Readiness
- Founder video: clarity, energy, authenticity
- Forward momentum and determination
- Demo video: real product vs. vaporware

## Input

Array of YC application objects with:
- `founders`: Array of founder info (name, background, role)
- `founder_video`: Video introduction (required)
- `demo_video`: Product demo video (optional)
- `what_company_does`: Company description (required)
- `why_pick_idea`: Motivation for the idea (required)
- `how_far_along`: Progress description
- `are_people_using`: Boolean for user traction
- `do_have_revenue`: Boolean for revenue traction
- Other optional fields: competitors, other_ideas, prev_accelerator, etc.

## Output

Probability distribution (array of numbers summing to ~1) where higher scores indicate founders more likely to thrive in YC's culture.

## Key Question

"Will they thrive in YC's intense, action-oriented, community-driven environment?"
