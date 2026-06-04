# Prompt Engineering Portfolio

Name: Palak
Date: June 1, 2026
LLM Used: ChatGPT (GPT-5.5)
Part 1: Prompt Design & Iteration
1.1 Scenario A: Technical Explanation
Goal

Explain the concept of Recursion to a 10-year-old child.

Initial Prompt (V1)

Explain recursion.

Output (V1)

Recursion is a programming technique where a function calls itself repeatedly until a base condition is met. It is commonly used in computer science to solve problems that can be broken into smaller subproblems.

Issues with V1
Too technical for a 10-year-old.
Uses unfamiliar terms like "function" and "base condition."
Lacks relatable examples.
Refined Prompt (V2)

Explain recursion to a 10-year-old using a simple example.

Output (V2)

Recursion is when something keeps repeating the same process on a smaller scale. Imagine opening a set of nesting dolls. Inside each doll is another smaller doll. You keep opening them until you reach the smallest one.

Improvements
Simpler language.
Uses a familiar example.
More age-appropriate.
Remaining Issues
Doesn't explain why recursion is useful.
Could be more engaging.
Final Prompt (V3)

You are an expert elementary school teacher. Explain recursion to a 10-year-old using a fun story, a real-life example, and simple language. Avoid technical words and end with a one-sentence summary.

Final Output

Imagine you have a magical box. Every time you open it, you find another smaller magical box inside. Then inside that box is an even smaller one. You keep opening boxes until you reach the tiniest box that has nothing inside.

Recursion works in a similar way. It solves a big problem by solving smaller versions of the same problem again and again until the problem becomes very small and easy to finish.

A real-life example is nesting dolls. Each doll contains a smaller version of itself.

Summary: Recursion means solving a problem by repeating the same process on smaller and smaller versions of that problem.

1.1 Scenario B: Professional Email
Goal

Draft an email declining a job offer politely while expressing continued interest in the company.

Initial Prompt (V1)

Write an email declining a job offer.

Output (V1)

Dear Sir/Madam,

Thank you for the job offer. I have decided not to accept it.

Regards,
[Name]

Issues with V1
Too short.
Sounds abrupt.
Does not express gratitude.
Does not maintain a positive relationship.
Refined Prompt (V2)

Write a polite email declining a job offer and thanking the company.

Output (V2)

Dear Hiring Manager,

Thank you for offering me the position. I appreciate the opportunity and the time spent reviewing my application.

Unfortunately, I have decided not to accept the offer.

Thank you again.

Best regards,
[Name]

Improvements
More polite.
Shows gratitude.
More professional tone.
Remaining Issues
Does not express interest in future opportunities.
Could sound warmer.
Final Prompt (V3)

You are a professional career advisor. Write a formal email declining a job offer while expressing gratitude, professionalism, and interest in future opportunities with the company.

Final Output

Dear Hiring Manager,

Thank you very much for offering me the position at your company. I sincerely appreciate the time and effort invested in the recruitment process and the opportunity to learn more about your organization.

After careful consideration, I have decided to decline the offer at this time. This was not an easy decision, as I was genuinely impressed by the company, its culture, and the team I had the pleasure of meeting.

I am grateful for the opportunity and hope to stay in touch. I would welcome the possibility of exploring future opportunities with your organization.

Thank you once again for your understanding and consideration.

Kind regards,

[Your Name]

1.1 Scenario C: Creative Content
Goal

Generate a creative marketing tagline for a new eco-friendly water bottle brand.

Initial Prompt (V1)

Create a tagline for a water bottle.

Output (V1)

Stay hydrated.

Issues with V1
Generic.
Not memorable.
Doesn't mention sustainability.
Doesn't target a specific audience.
Refined Prompt (V2)

Create a tagline for an eco-friendly water bottle.

Output (V2)

Drink Green, Live Clean.

Improvements
Includes sustainability.
More memorable.
Remaining Issues
Somewhat common.
Doesn't communicate brand identity.
Final Prompt (V3)

You are an award-winning marketing copywriter. Create 10 memorable taglines for a premium eco-friendly water bottle brand aimed at environmentally conscious young adults. Keep them short and impactful.

Final Output
Refresh Yourself. Respect the Planet.
Sip Smart. Live Green.
Every Refill Matters.
Hydration with Purpose.
Drink Clean. Think Green.
Refill the Future.
Carry Change.
Sustainable by Design.
Good for You. Better for Earth.
One Bottle. Endless Impact.
1.2 Iteration Documentation
Scenario A – Technical Explanation
Version	Prompt	What Changed	Why This Improved the Output
V1	Explain recursion	N/A	N/A
V2	Explain recursion to a 10-year-old using a simple example	Added target audience and example requirement	Made explanation easier to understand
V3	Added teacher role, story, example, simple language, and summary	Added role assignment and context	Increased engagement and clarity
Scenario B – Professional Email
Version	Prompt	What Changed	Why This Improved the Output
V1	Write an email declining a job offer	N/A	N/A
V2	Added politeness and gratitude	Added tone requirements	More professional communication
V3	Added career advisor role and future interest requirement	Added role and context	Stronger business communication and relationship-building
Scenario C – Creative Content
Version	Prompt	What Changed	Why This Improved the Output
V1	Create a tagline for a water bottle	N/A	N/A
V2	Added eco-friendly context	Added product positioning	More relevant output
V3	Added copywriter role, audience, and quantity requirement	Added role assignment and detailed context	Produced stronger, more targeted marketing content
1.3 Role and Context Analysis

Role assignment significantly improved the quality of the outputs. When the model was instructed to act as an elementary school teacher, it generated explanations that were simpler and more suitable for children. Similarly, assigning the role of a professional career advisor resulted in a more polished and professional email.

Context setting also improved the outputs by providing information about the audience and purpose. For example, specifying that the water bottle brand targeted environmentally conscious young adults helped generate taglines that matched the brand's values. Without context, the responses were generic and less useful.

Combining role assignment and context reduced ambiguity and guided the model toward producing more relevant, accurate, and engaging content. This demonstrates how effective prompt engineering can significantly improve LLM performance.
