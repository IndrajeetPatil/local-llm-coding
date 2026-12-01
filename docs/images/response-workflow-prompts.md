# Response workflow generation prompt

Built-in image generation; opaque paper background. Asset:
`response-workflow.png`. The Copilot mark matches the product logo in
`local-inference.png`; the Ollama mark is illustrative.

Use case: infographic-diagram
Asset type: scientific workflow infographic for repository documentation, landscape 3:2, high resolution, large readable labels.
Title verbatim: "How a local response becomes an action"
Style: Warm paper #faf8f4, ink #201d18 headings, muted ink #5d574c notes, hairline #e3ded2 rules, sparse teal #14584d arrows. Fraunces-like serif title and Hanken Grotesk-like sans labels. Flat precise technical illustration with ample whitespace, no shadows, gradients, glossy effects, invented numbering, or decoration. Use the exact GitHub Copilot product mark from `local-inference.png` beside the Copilot CLI name. Use a monochrome Qwen mark beside Qwen3.5 and an illustrative monochrome Ollama llama mark beside Ollama, plus small chip, document, terminal, shield, and denied circle icons.
Layout: clear top left-to-right response pipeline, with a lower tool loop. One thin enclosing boundary labelled "Apple Silicon Mac · default loopback inference".
Top row three stages:
"Qwen3.5" / "Generates text or a tool proposal" with CPU + GPU chip icons underneath.
Arrow to "Ollama" / "OpenAI-compatible Chat Completions".
Arrow to "Copilot CLI" / "Assembles and interprets the response".
Above the Ollama-to-Copilot arrow label "HTTP · 127.0.0.1:11434" and "Streaming: SSE carrying JSON deltas".
Beneath the left-center of the row an open hairline-ruled protocol strip titled "A shared message format". Two short lines on the left verbatim "Stream: choices[0].delta" and "Non-stream: choices[0].message", and a small note to the right of a vertical divider "content = text · tool_calls = structured proposals". Do not draw raw JSON examples.
From Copilot CLI branch right to a terminal icon "Text content" / "Display in terminal".
From Copilot CLI branch downward to "Structured tool call" → "Copilot permission check". From check draw a vertical arrow straight down labelled "Allowed" to "Execute local tool" with file icon and small label "Read / edit project files". From check draw a separate horizontal arrow straight right labelled "Denied" to "No execution" with cross circle icon, with no connection to the Allowed path. From "Execute local tool" route one continuous teal return connector down, left, up through the empty vertical gutter between "A shared message format" and the tool branch, left, and up with an arrowhead into the bottom of "Ollama" (NOT to Qwen directly), labelled "Tool result → next request" beside the lower horizontal segment. Do not let this return connector touch or pass through "A shared message format" or cross other arrows. Results and assistant tool calls are added to conversation for another inference turn.
Three short footer notes verbatim in a bottom strip: "The model proposes; Copilot executes permitted tools.", "OpenAI-compatible describes the protocol, not a cloud destination.", and "Plain text that looks like a tool call does not execute."
Accuracy constraints: no cloud icons, no network sandbox claim, no jq in the interactive pipeline. Show generation before API encoding. Tool loop repeats as needed before final reply. No implication every response executes a tool. All arrows must connect only their stated stages. Avoid excessive text, tiny type, and decorative boxes.
