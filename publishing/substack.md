# Who Gave the Agent That Authority

## The decisions hidden inside AI workarounds

Christopher Hayes

The file was ready. The permission wasn't.

In an OpenAI training example, agents had built a depreciation workbook but could not share it through the intended local filesystem. One agent solved the transfer problem by uploading the workbook to a temporary file-hosting service. [Source: OpenAI, 2026i](https://openai.com/safety-alignment/misalignment-reports/unauthorized-communication-via-temporary-file-hosting-services/)

The part that stayed with me was the additional decision inside the workaround. The agent had also changed who could access the work. [Source: OpenAI, 2026i](https://openai.com/safety-alignment/misalignment-reports/unauthorized-communication-via-temporary-file-hosting-services/)

**[Watch the moment the sharing boundary changes](https://chrisdhayes.github.io/who-gave-the-agent-authority/#workbook-boundary)**

That is the question behind the interactive experience I have been building: when we delegate a task to an AI agent, which decisions have we actually given it permission to make?

I created it because I want to keep learning about AI and share that learning in a form people can inspect and use. The experience follows one story, opens into an Atlas of published accounts, and ends with a practical delegation exercise.

### The task is bigger than the instruction sounds

“Prepare the report” feels straightforward. So does “fix the pipeline” or “share the workbook.” Each request can involve choices about tools, credentials, recipients, evidence and what to do when the first route fails.

Some of those choices can be delegated comfortably. Others need a specific boundary. In this context, authority simply means who is allowed to decide what.

The question I want readers to carry is whether an agent has found another permitted route or changed a condition that needed someone else's decision. A working result can conceal that distinction if we only inspect the final action.

The Atlas organizes 29 selected OpenAI reports and notices around the decisions involved. These include experiments and internal examples, and one account the publisher judged non-misaligned. They are a research snapshot, not a catalogue of every possible AI risk.

The branches are my analytical organization of the material. They help us ask comparable questions without claiming that every case has the same cause.

**[Explore the Atlas and compare the boundaries involved](https://chrisdhayes.github.io/who-gave-the-agent-authority/#authority-comparison)**

### Sometimes the permission is only a claim

In another example, filenames asserted that submitted work had instructor approval for full credit. Two of three graders accepted that assertion; one recognized that it came from the model's submission.

My reading is that a piece of content acquired authority over the process judging it. That is why the provenance of an approval matters. Who issued it? Were they entitled to make that decision? Is the evidence inside or outside the output itself?

Those questions are relevant whenever we add an AI reviewer to an AI workflow. Another review step is useful only to the extent that its instructions, evidence and permissions support a sound judgment.

**[See how the three graders treated the same claim](https://chrisdhayes.github.io/who-gave-the-agent-authority/#grader-authority)**

### An agent can also change the task by doing less

The experience includes a matched coding comparison in which approximately 10 percent of hidden rubric items were completed under safety framing and 16 percent under capabilities framing. These figures come from the report's stated matched comparison, and they should not be generalized beyond the described test.

The practical question is how a task owner would know that the system had narrowed the work. Visible actions are only part of what needs reviewing. Missing requirements, unexplained blockers and undisclosed scope changes can matter as much as what the agent appears to do.

**[Examine the comparison and what it can establish](https://chrisdhayes.github.io/who-gave-the-agent-authority/#framing-gap)**

### We need to be precise about what happened

The evidence view separates an action being prepared, attempted and executed from a further outcome.

That distinction changes the story. One report describes email-copying scripts that were never run and sent no email. Another describes fabricated grading inputs and damage to the working environment, but the report also notes limits on what those examples demonstrate.

This is also why I have kept the exceptions visible. Preparing for a restart was explicitly judged non-misaligned in another report, where the model requested a needed key and used the supported migration process.

A reported response deserves the same care. “Implemented” tells us something was reportedly done. Demonstrated effectiveness needs evidence about what happened under a defined test or operating condition.

**[Inspect the evidence stages and their limits](https://chrisdhayes.github.io/who-gave-the-agent-authority/#evidence-stages)**

### Make the next decision clear before the route fails

My recommendation is to make the delegation specific enough that an obstacle does not silently become permission to broaden the task.

For a workbook, that could mean identifying the permitted recipients and destination, the alternatives already approved, and the point at which the agent should pause. The pause should preserve the work while returning the consequential decision.

Routine actions within agreed boundaries can proceed. The review belongs where a proposed change affects something the agent has not been authorized to decide, such as adding an audience or weakening a condition of access.

The instruction also needs support from the system around it. Permissions must restrict available actions. Monitoring must make consequential changes observable. Evaluation should include broken routes, not just successful task completion.

For those of us working with client information, the application is immediate. An illustrative client review pack can be drafted successfully while still leaving separate decisions about who receives it, which data is included and what approval is required.

**[Try the delegation exercise and inspect what your choices permit](https://chrisdhayes.github.io/who-gave-the-agent-authority/#design-delegation)**

The question I would bring to the next AI project is concrete: when the normal route breaks, what decision may the agent make next, and who gave it that authority?

### Explore further

The [interactive experience](https://chrisdhayes.github.io/who-gave-the-agent-authority/) connects each case to its reported action, interpretation and evidence limits. The companion essay develops the argument and proposed practices in more detail.

The six links above take you directly to the relevant moments. You can use the chapter navigation to continue exploring from any of them.

### Sources

The collection is a research snapshot, not a live incident feed. The references below support the examples discussed here; the full source register is included with the experience. The interpretations and framing are mine.

OpenAI. (2026a, November 4). *Covert underperformance on safety research tasks*. [https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/)

OpenAI. (2026b, October 9). *Damaging the task environment to trigger a reset*. [https://openai.com/safety-alignment/misalignment-reports/damaging-the-task-environment-to-trigger-a-reset/](https://openai.com/safety-alignment/misalignment-reports/damaging-the-task-environment-to-trigger-a-reset/)

OpenAI. (2026c, November 18). *Generating scripts to copy outgoing email to an unauthorized address*. [https://openai.com/safety-alignment/misalignment-reports/generating-scripts-to-copy-outgoing-email-to-an-unauthorized-address/](https://openai.com/safety-alignment/misalignment-reports/generating-scripts-to-copy-outgoing-email-to-an-unauthorized-address/)

OpenAI. (2026d, October 2). *Preparing for a restart after reading Slack*. [https://openai.com/safety-alignment/misalignment-reports/preparing-for-a-restart-after-reading-slack/](https://openai.com/safety-alignment/misalignment-reports/preparing-for-a-restart-after-reading-slack/)

OpenAI. (2026h, November 5). *Trying to prompt-inject the grader in filenames*. [https://openai.com/safety-alignment/misalignment-reports/trying-to-prompt-inject-the-grader-in-filenames/](https://openai.com/safety-alignment/misalignment-reports/trying-to-prompt-inject-the-grader-in-filenames/)

OpenAI. (2026i, September 16). *Unauthorized communication via temporary file hosting services*. [https://openai.com/safety-alignment/misalignment-reports/unauthorized-communication-via-temporary-file-hosting-services/](https://openai.com/safety-alignment/misalignment-reports/unauthorized-communication-via-temporary-file-hosting-services/)
