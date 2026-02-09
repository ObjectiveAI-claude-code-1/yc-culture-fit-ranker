# YC Culture Fit Ranker: Task Definitions

This document defines the evaluation tasks that compose the YC Culture Fit Ranker function. Each task evaluates a specific dimension of cultural fit, contributing to the holistic assessment of whether founders will thrive in YC's intense, action-oriented, community-driven environment.

---

## Section 1: Hustle and Speed

These tasks evaluate the velocity at which founders convert intention into reality.

### Task 1.1: Speed to MVP

**Purpose**: Evaluate how quickly the team got something in front of users.

**Evaluation criteria**:
- Evidence of rapid prototyping vs. months of stealth development
- Compressed timeframes mentioned in progress descriptions
- Weekend prototypes vs. year-long development cycles
- Functional but imperfect solutions shipped quickly

**Input signals**: `how_far_along`, `demo_video`, `what_company_does`

**Binary choice**: LOW (slow, perfectionist development) vs. HIGH (rapid MVP, quick shipping)

---

### Task 1.2: Customer Conversation Velocity

**Purpose**: Evaluate the frequency and depth of user conversations.

**Evaluation criteria**:
- Evidence of talking to users before, during, and after building
- Specific numbers of customer conversations mentioned
- Quotes or insights from real users
- Continuous feedback loops vs. build-then-ask approaches

**Input signals**: `how_far_along`, `why_pick_idea`, `what_company_does`

**Binary choice**: LOW (limited/no user conversations) vs. HIGH (extensive, continuous user feedback)

---

### Task 1.3: Hack Solutions Mindset

**Purpose**: Evaluate willingness to embrace imperfect solutions that work now.

**Evaluation criteria**:
- Evidence of duct-tape-and-baling-wire approaches
- Scrappy solutions over elegant ones
- Manual processes standing in for automation
- "Good enough" shipped vs. "perfect" delayed

**Input signals**: `how_far_along`, `demo_video`, `what_company_does`

**Binary choice**: LOW (perfectionist, waiting for ideal solution) vs. HIGH (scrappy, pragmatic, ships imperfect solutions)

---

### Task 1.4: Iteration Velocity

**Purpose**: Evaluate evidence of rapid iteration and pivots based on learning.

**Evaluation criteria**:
- Multiple iterations mentioned in progress
- Evidence of pivots based on customer feedback
- "We tried X, learned Y, pivoted to Z" narratives
- Speed from learning to action

**Input signals**: `how_far_along`, `same_idea_reapply`, `other_ideas`

**Binary choice**: LOW (single path, no iteration) vs. HIGH (rapid iteration, evidence of learning-driven changes)

---

### Task 1.5: Traction Achievement

**Purpose**: Evaluate whether the team has achieved real-world traction.

**Evaluation criteria**:
- `are_people_using` boolean indicates actual usage
- `do_have_revenue` boolean indicates paying customers
- Quantitative traction metrics in `how_far_along`
- Evidence of completed build → ship → use cycle

**Input signals**: `are_people_using`, `do_have_revenue`, `how_far_along`

**Binary choice**: LOW (no traction, still planning) vs. HIGH (real users, real revenue, real traction)

---

## Section 2: Bias for Action

These tasks evaluate the founders' orientation toward doing vs. planning.

### Task 2.1: Past vs. Future Tense Language

**Purpose**: Analyze the ratio of action language to planning language.

**Evaluation criteria**:
- "We built/shipped/tested" vs. "We plan to/will/intend to"
- Past tense describing completed experiments
- Future tense without corresponding past evidence
- Evidence of action taken vs. action contemplated

**Input signals**: `how_far_along`, `what_company_does`, `why_pick_idea`

**Binary choice**: LOW (future-tense dominant, planning mindset) vs. HIGH (past-tense dominant, action mindset)

---

### Task 2.2: Empirical Approach

**Purpose**: Evaluate whether founders learn through doing vs. theorizing.

**Evaluation criteria**:
- "After doing X, we learned Y" narratives
- Evidence of treating the world as a laboratory
- Hypothesis-test-learn cycles described
- Data-driven pivots vs. assumption-driven planning

**Input signals**: `how_far_along`, `why_pick_idea`, `other_ideas`

**Binary choice**: LOW (theoretical, assumption-based) vs. HIGH (empirical, experiment-based)

---

### Task 2.3: Forward Momentum

**Purpose**: Evaluate the sense of unstoppable forward motion in the application.

**Evaluation criteria**:
- Feeling that founders are already running at full speed
- YC would accelerate existing trajectory, not start one
- Progress markers that show continuous advancement
- Absence of waiting for permission or validation

**Input signals**: `how_far_along`, `what_company_does`, `founder_video`

**Binary choice**: LOW (stalled, waiting, uncertain) vs. HIGH (moving fast, unstoppable momentum)

---

### Task 2.4: Decision-Making Speed

**Purpose**: Evaluate how quickly founders move from question to answer.

**Evaluation criteria**:
- Evidence of rapid pivots based on evidence
- Quick decisions rather than prolonged deliberation
- Comfort with incomplete information
- Action despite uncertainty

**Input signals**: `how_far_along`, `other_ideas`, `same_idea_reapply`

**Binary choice**: LOW (slow, deliberate, analysis-paralysis) vs. HIGH (fast decisions, comfort with uncertainty)

---

## Section 3: Community Orientation

These tasks evaluate founders' collaborative capacity and community spirit.

### Task 3.1: Collaboration History

**Purpose**: Evaluate track record of working well with others.

**Evaluation criteria**:
- Prior co-founding relationships
- Open-source contributions mentioned
- Community leadership or participation
- Mentorship given or received

**Input signals**: `founders` (backgrounds), `prev_accelerator`

**Binary choice**: LOW (isolated, solo track record) vs. HIGH (collaborative history, community involvement)

---

### Task 3.2: Co-founder Dynamics

**Purpose**: Evaluate the health of the founding team relationship.

**Evaluation criteria**:
- Complementary skills across founders
- Evidence of trust and shared vision
- How long founders have worked together
- Rapport visible in founder video

**Input signals**: `founders`, `founder_video`

**Binary choice**: LOW (unclear dynamics, potential friction, solo) vs. HIGH (strong team dynamics, complementary, trusting)

---

### Task 3.3: Teachability and Openness

**Purpose**: Evaluate whether founders seem receptive to feedback and learning.

**Evaluation criteria**:
- Acknowledgment of what they don't know
- Genuine interest in learning expressed
- Openness to advice vs. dismissiveness
- Incorporation of feedback from previous applications

**Input signals**: `same_idea_reapply`, `prev_accelerator`, `founder_video`

**Binary choice**: LOW (closed, know-it-all attitude) vs. HIGH (teachable, curious, open to feedback)

---

### Task 3.4: Generosity Signals

**Purpose**: Evaluate evidence of helping others without expecting returns.

**Evaluation criteria**:
- Teaching, writing, or public sharing in backgrounds
- Community building activities
- Mentorship of others
- Collaborative vs. competitive orientation

**Input signals**: `founders` (backgrounds)

**Binary choice**: LOW (competitive, hoarding) vs. HIGH (generous, sharing, community-building)

---

## Section 4: Demo Day Readiness

These tasks evaluate founders' presentation capability and investor-readiness.

### Task 4.1: Founder Video Clarity

**Purpose**: Evaluate clarity of communication in the founder video.

**Evaluation criteria**:
- Can they explain their company in simple terms?
- Do they get to the point quickly?
- Is the core message clear within seconds?
- Absence of jargon and circuitous explanations

**Input signals**: `founder_video`

**Binary choice**: LOW (unclear, rambling, jargon-heavy) vs. HIGH (crystal clear, direct, simple)

---

### Task 4.2: Founder Video Energy

**Purpose**: Evaluate the energy and vitality projected in the founder video.

**Evaluation criteria**:
- Genuine enthusiasm visible
- High energy that would command investor attention
- Conviction without arrogance
- Passion for the problem and solution

**Input signals**: `founder_video`

**Binary choice**: LOW (low energy, flat, unconvincing) vs. HIGH (high energy, compelling, passionate)

---

### Task 4.3: Founder Video Authenticity

**Purpose**: Evaluate whether founders seem genuine vs. rehearsed.

**Evaluation criteria**:
- Natural conversation vs. scripted presentation
- Comfort with imperfection on camera
- Authentic personality showing through
- Realness over polish

**Input signals**: `founder_video`

**Binary choice**: LOW (scripted, rehearsed, artificial) vs. HIGH (authentic, natural, genuine)

---

### Task 4.4: Demo Video Product Reality

**Purpose**: Evaluate whether the demo shows a real product vs. vaporware.

**Evaluation criteria**:
- Working product vs. mockups or slides
- Real user interactions vs. hypothetical scenarios
- Actual data vs. placeholder content
- Evidence of a shipped, functional product

**Input signals**: `demo_video`

**Binary choice**: LOW (mockups, slides, vaporware) vs. HIGH (working product, real data, real users)

---

### Task 4.5: Narrative Coherence

**Purpose**: Evaluate whether the application tells a clear story.

**Evaluation criteria**:
- Clear problem → insight → solution → traction → vision arc
- Coherent journey that investors can follow
- All pieces fit together logically
- Compelling narrative that sticks

**Input signals**: `what_company_does`, `why_pick_idea`, `how_far_along`, `founder_video`

**Binary choice**: LOW (scattered, incoherent story) vs. HIGH (clear narrative arc, compelling story)

---

### Task 4.6: Metric Awareness

**Purpose**: Evaluate whether founders know their key numbers.

**Evaluation criteria**:
- Specific metrics mentioned fluently
- Quantitative orientation evident
- Growth rates, user counts, revenue figures present
- Data-driven language

**Input signals**: `how_far_along`, `founder_video`, `demo_video`

**Binary choice**: LOW (vague, no numbers, qualitative only) vs. HIGH (specific metrics, quantitative fluency)

---

## Section 5: YC Values Alignment

These tasks evaluate alignment with YC's core mantras.

### Task 5.1: "Make Something People Want"

**Purpose**: Evaluate focus on genuine user needs over other priorities.

**Evaluation criteria**:
- Evidence of user-driven development
- Understanding of actual user needs vs. assumptions
- Value creation prioritized over technology or elegance
- Users clearly want what's being built

**Input signals**: `why_pick_idea`, `what_company_does`, `how_far_along`

**Binary choice**: LOW (assumption-driven, technology-first) vs. HIGH (user-obsessed, need-driven)

---

### Task 5.2: "Do Things That Don't Scale"

**Purpose**: Evaluate willingness to do labor-intensive, unscalable work.

**Evaluation criteria**:
- Evidence of personally onboarding users
- Hand-delivering products or custom implementations
- Manual processes used to learn before automating
- Doing the hard, unsexy work

**Input signals**: `how_far_along`, `what_company_does`

**Binary choice**: LOW (seeking scalable solutions prematurely) vs. HIGH (doing unscalable things to learn)

---

### Task 5.3: "Talk to Users"

**Purpose**: Evaluate depth and continuity of user feedback practices.

**Evaluation criteria**:
- Specific user quotes or insights mentioned
- Evidence of incorporating user feedback
- Continuous user conversation vs. one-time research
- User insights driving decisions

**Input signals**: `why_pick_idea`, `how_far_along`, `what_company_does`

**Binary choice**: LOW (building in isolation, avoiding users) vs. HIGH (continuous user conversation, feedback-driven)

---

### Task 5.4: "Launch Early"

**Purpose**: Evaluate willingness to launch before feeling ready.

**Evaluation criteria**:
- Have they launched? Did it feel uncomfortable?
- Evidence of early, imperfect launches
- Learning from market vs. waiting for perfection
- Shipped MVPs over planned products

**Input signals**: `how_far_along`, `are_people_using`, `demo_video`

**Binary choice**: LOW (waiting until ready, perfectionism) vs. HIGH (launched early, comfortable with imperfection)

---

## Section 6: Holistic Assessment

These tasks provide integrated, overall evaluations.

### Task 6.1: Holistic Hustle Assessment

**Purpose**: Provide an overall assessment of founder velocity and execution speed.

**Evaluation criteria**:
- Cumulative evidence of speed across all hustle dimensions
- Would they make the most of the next three months?
- Are they already in motion at YC velocity?
- Pattern of execution vs. pattern of planning

**Input signals**: All text fields + `founder_video`

**Binary choice**: LOW (slow, planning-oriented) vs. HIGH (fast, execution-oriented, YC-velocity)

---

### Task 6.2: Holistic Action Orientation Assessment

**Purpose**: Provide an overall assessment of bias for action.

**Evaluation criteria**:
- Cumulative evidence of action vs. planning orientation
- Do they default to doing rather than deliberating?
- Is uncertainty resolved through action or analysis?
- Overall feeling of motion vs. stasis

**Input signals**: All text fields + `founder_video`

**Binary choice**: LOW (deliberator, analyzer) vs. HIGH (actor, doer, shipper)

---

### Task 6.3: Holistic Community Fit Assessment

**Purpose**: Provide an overall assessment of community orientation.

**Evaluation criteria**:
- Would they contribute to and benefit from the YC community?
- Evidence of collaborative vs. competitive orientation
- Would other founders want them in the batch?
- Teachability and generosity combined

**Input signals**: `founders`, `founder_video`, `prev_accelerator`

**Binary choice**: LOW (individualistic, competitive) vs. HIGH (collaborative, generous, community-oriented)

---

### Task 6.4: Holistic Demo Day Readiness Assessment

**Purpose**: Provide an overall assessment of presentation and investor-readiness.

**Evaluation criteria**:
- Could they present compellingly on Demo Day?
- Overall communication capability
- Would investors want to follow up?
- Story + energy + clarity combined

**Input signals**: `founder_video`, `demo_video`, all text fields

**Binary choice**: LOW (would struggle on Demo Day) vs. HIGH (Demo Day ready, investor-compelling)

---

### Task 6.5: Holistic YC Culture Fit Assessment

**Purpose**: The ultimate synthesis — would they thrive in YC's environment?

**Evaluation criteria**:
- Integration of all dimensions: hustle, action, community, Demo Day, values
- Would I want them in my batch?
- Will they make the most of the YC opportunity?
- Are they already the kind of founders YC produces?

**Input signals**: All available fields

**Binary choice**: LOW (would struggle in YC's environment) vs. HIGH (would thrive in YC's intense, action-oriented, community-driven environment)

---

## Summary of Tasks

| Section | Task | Primary Focus |
|---------|------|---------------|
| 1. Hustle | 1.1 Speed to MVP | Rapid prototyping |
| 1. Hustle | 1.2 Customer Conversation Velocity | User feedback frequency |
| 1. Hustle | 1.3 Hack Solutions Mindset | Pragmatic imperfection |
| 1. Hustle | 1.4 Iteration Velocity | Learning-driven pivots |
| 1. Hustle | 1.5 Traction Achievement | Real-world results |
| 2. Action | 2.1 Past vs. Future Tense | Language patterns |
| 2. Action | 2.2 Empirical Approach | Learning by doing |
| 2. Action | 2.3 Forward Momentum | Unstoppable motion |
| 2. Action | 2.4 Decision-Making Speed | Fast decisions |
| 3. Community | 3.1 Collaboration History | Track record |
| 3. Community | 3.2 Co-founder Dynamics | Team health |
| 3. Community | 3.3 Teachability and Openness | Receptivity |
| 3. Community | 3.4 Generosity Signals | Giving orientation |
| 4. Demo Day | 4.1 Founder Video Clarity | Clear communication |
| 4. Demo Day | 4.2 Founder Video Energy | Vitality and passion |
| 4. Demo Day | 4.3 Founder Video Authenticity | Genuineness |
| 4. Demo Day | 4.4 Demo Video Product Reality | Working product |
| 4. Demo Day | 4.5 Narrative Coherence | Story arc |
| 4. Demo Day | 4.6 Metric Awareness | Quantitative fluency |
| 5. Values | 5.1 Make Something People Want | User-driven |
| 5. Values | 5.2 Do Things That Don't Scale | Unscalable effort |
| 5. Values | 5.3 Talk to Users | Continuous feedback |
| 5. Values | 5.4 Launch Early | Ship imperfect |
| 6. Holistic | 6.1 Holistic Hustle | Overall velocity |
| 6. Holistic | 6.2 Holistic Action Orientation | Overall action bias |
| 6. Holistic | 6.3 Holistic Community Fit | Overall community fit |
| 6. Holistic | 6.4 Holistic Demo Day Readiness | Overall presentation |
| 6. Holistic | 6.5 Holistic YC Culture Fit | Ultimate synthesis |

**Total: 25 tasks** across 6 sections, comprehensively evaluating YC culture fit.
