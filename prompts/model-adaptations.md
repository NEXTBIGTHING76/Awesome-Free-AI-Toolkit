# ChatGPT and Claude prompt adaptations

Most prompts in this toolkit are intentionally portable: plain text, clear context, and explicit output requests work in either standard chat. The examples below show optional wording changes—not exclusive features or guaranteed performance. Use whichever phrasing gives you a clearer result in the current interface.

## Start a reusable conversation

**ChatGPT-oriented wording**

> For this conversation, act as my [role]. Help me with [goal]. First ask up to two questions if essential details are missing. Otherwise, state any assumptions and give the result in [format]. Separate verified facts from suggestions and flag anything I should check.

**Claude-oriented wording**

> I’d like your help as a [role] with [goal]. Use the context below. If a key detail is missing, ask me before proceeding; otherwise, briefly note assumptions. Return [format], distinguish facts from suggestions, and flag anything that needs verification.

## Work through a long task in manageable steps

**ChatGPT-oriented wording**

> Break [task] into a short sequence. Do only step 1 now: [first step]. Tell me what input you need next and wait for my response before moving on.

**Claude-oriented wording**

> Let’s handle [task] step by step. Start with [first step] only. After sharing the result, tell me the single most useful next input and pause for my reply.

## Ask for a careful review

**ChatGPT-oriented wording**

> Review [text/code/plan] against these criteria: [criteria]. Identify the highest-impact issues first, explain why each matters, and suggest a minimal fix. Do not invent missing context; ask if needed.

**Claude-oriented wording**

> Please review [text/code/plan] using [criteria]. Prioritize consequential issues, explain the reasoning, and propose the smallest useful changes. Clearly label uncertainty and ask about any context that would change your review.

## When either version hits a limit

Save your own working notes (goal, constraints, decisions, and next step) and paste them into a new chat. Do not assume chat history, memory, file access, or usage limits are the same across products or accounts.
