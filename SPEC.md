Create a vector function that ranks YC applications by YC cultural fit.

Input schema:
- type: object with 'items' array
- items: array of application objects (minItems: 2)
- Each application has: founders (array with name, background, role), founder_video (video), demo_video (video), what_company_does (string), what_company_will_make (string), why_pick_idea (string), who_are_competitors (string), money (string), how_far_along (string), are_people_using (boolean), do_have_revenue (boolean), prev_accelerator (string), same_idea_reapply (string), other_ideas (string), category (string)
- Required fields: founders, founder_video, what_company_does, why_pick_idea

Output: Probability distribution (array of numbers summing to ~1) where higher scores indicate better YC fit.

Evaluation criteria - Hustle, Bias for Action, Community:
1. Hustle and Speed: Speed to MVP, customer conversations, hack solutions, velocity indicators in 'how far along'.
2. Bias for Action: 'We built/shipped/tested' vs 'We plan to'. Empirical approach. Forward momentum.
3. Community Orientation: Collaboration history, generosity signals, works well with co-founders/mentors.
4. Demo Day Readiness: Presentation capability in video, metric awareness, investor empathy.
5. YC Values Alignment: Make something people want, do things that don't scale, talk to users, launch early.

Key signals:
- are_people_using and do_have_revenue indicate traction and action
- how_far_along reveals execution velocity
- demo_video shows product reality vs vaporware
- other_ideas reveals iteration vs fixation

Key question: 'Will they thrive in YC's intense, action-oriented, community-driven environment?'

Video signals: Energy, directness, clarity, scrappiness, comfort with imperfection.