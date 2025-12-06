As a user, I want a clear, concise guide to Box Breathing, so that I can quickly use the technique to calm down during a stressful moment.

As a stressed student, I want to get a supportive message from the AI, so that I can feel momentarily better without needing to talk to a person. (Acceptance Criteria below)

As a busy professional, I want a list of simple relaxation tips (like stretching or a short walk), so that I can easily incorporate stress reduction into my workday.

As a user new to wellness, I want the website's design to be calming and easy to navigate, so that I don't feel overwhelmed while looking for help.

As a user, I want to see an explanation of the benefits of breathing exercises, so that I'm motivated to practice them regularly.

As a user, I want to read a daily affirmation/positivity message on the homepage, so that I can start my day with a better mindset. (Acceptance Criteria below)

As a user, I want the website to be accessible on my phone, so that I can use the breathing guides anytime, anywhere. (Acceptance Criteria below)

As a user, I want to know which AI model is generating the messages, so that I trust the source of the supportive text.

As a user, I want a separate page for all breathing techniques, so that I can compare them and choose the right one for my needs.

As a user, I want to be able to trigger the AI message multiple times, so that I can receive several supportive thoughts. (Acceptance Criteria below)


Given I am on the AI Support Page
When I click the "Generate Support Message" button
Then the HuggingFace API is called
And a short, supportive, non-critical text message appears on the screen

Given I visit the Home page
When the page fully loads
Then a static, uplifting "Daily Affirmation" is displayed prominently
And the message does not require an API call

Given I am viewing the website on a mobile device (screen width < 768px)
When I navigate through the pages
Then the text remains legible without horizontal scrolling
And the navigation menu collapses into a mobile-friendly icon

Given I am on the AI Support Page and have already generated one message
When I click the "Generate Support Message" button again
Then a new, unique supportive message is generated and displayed

Given I am on the Breathing Exercises page
When I select the "4-7-8 Breathing" guide
Then I see a step-by-step instruction list
And an explanation of how to perform the technique correctly