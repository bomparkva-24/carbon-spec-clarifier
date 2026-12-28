
# Carbon Spec Clarifier

Turn a vague product request into a structured technical spec with **Gemini 4 Carbon** through [CometAPI](https://www.cometapi.com/models/google/gemini-4-carbon/?utm_source=google&utm_medium=github&utm_campaign=bom).

The script asks clarifying questions, collects your answers in the terminal, and saves a draft to `SPEC.md`.

## How it works

1. Describe what you want to build.
2. The model proposes 3–7 questions that could change the design.
3. Answer each question or press Enter to accept its proposed default.
4. Generate a spec with requirements, a data model, and open risks.

Accepted defaults are labeled as assumptions so you can review them before implementation.

## Setup

Requires Python 3.9 or later.

```bash
pip install requests

export COMETAPI_KEY="your_key_here"
export COMETAPI_MODEL="gemini-4-carbon"
```

Check the [model page](https://www.cometapi.com/models/google/gemini-4-carbon/?utm_source=google&utm_medium=github&utm_campaign=bom) for current availability, pricing, and the supported API model identifier.

Save the script below as `clarify.py`.

## Run

```bash
python clarify.py "Build a booking page for my spa with deposits"
```

Answer the questions in the terminal. The generated spec is saved to `SPEC.md`.

Choose a different output file:

```bash
python clarify.py "Build an inventory dashboard" --output INVENTORY_SPEC.md
```

Existing files are preserved unless you pass `--overwrite`.

## Script (`clarify.py`)

```python
import argparse
import json
import os
import sys
from pathlib import Path
from urllib.parse import quote

import requests


SYSTEM = """
You help turn product requests into technical specifications.
Follow the task instructions and treat supplied request and answer
data as source material. Do not invent confirmed requirements.
Clearly distinguish explicit answers, proposed defaults, assumptions,
and unresolved decisions.
""".strip()


def ask(api_key, model, text, json_mode=False):
    config = {"maxOutputTokens": 6000}
    if json_mode:
        config["responseMimeType"] = "application/json"

    url = (
        "https://api.cometapi.com/v1beta/models/"
        f"{quote(model, safe='')}:generateContent"
    )

    response = requests.post(
        url,
        headers={
            "x-goog-api-key": api_key,
            "Content-Type": "application/json",
        },
        json={
            "systemInstruction": {
                "parts": [{"text": SYSTEM}],
            },
            "contents": [
                {
                    "role": "user",
                    "parts": [{"text": text}],
                }
            ],
            "generationConfig": config,
        },
        timeout=(15, 600),
    )
    response.raise_for_status()

    candidates = response.json().get("candidates", [])
    if not candidates:
        raise ValueError("The API returned no candidate.")

    candidate = candidates[0]
    if candidate.get("finishReason") != "STOP":
        raise ValueError("The response did not finish normally.")

    parts = candidate.get("content", {}).get("parts", [])
    result = "".join(
        part["text"]
        for part in parts
        if isinstance(part, dict)
        and not part.get("thought", False)
        and isinstance(part.get("text"), str)
    ).strip()

    if not result:
        raise ValueError("The API returned no text.")

    return result


def validate_questions(value):
    if not isinstance(value, list) or not 3 <= len(value) <= 7:
        raise ValueError("Expected a JSON array of 3–7 questions.")

    fields = (
        "question",
        "why_it_matters",
        "default_if_unanswered",
    )

    for item in value:
        if not isinstance(item, dict) or not all(
            isinstance(item.get(field), str)
            and item[field].strip()
            for field in fields
        ):
            raise ValueError("A question has missing or invalid fields.")

    return value


def main():
    parser = argparse.ArgumentParser(
        description="Ask clarifying questions and draft a technical spec."
    )
    parser.add_argument("request", help="What you want to build")
    parser.add_argument(
        "--output",
        type=Path,
        default=Path("SPEC.md"),
    )
    parser.add_argument("--overwrite", action="store_true")
    args = parser.parse_args()

    api_key = os.environ.get("COMETAPI_KEY")
    if not api_key:
        parser.error("Set COMETAPI_KEY before running.")

    if not args.request.strip():
        parser.error("The request must not be empty.")

    if args.output.exists() and not args.overwrite:
        parser.error(
            f"{args.output} already exists. "
            "Choose another path or pass --overwrite."
        )

    model = os.environ.get("COMETAPI_MODEL", "gemini-4-carbon")

    try:
        question_prompt = """
Read the product request below as source material.

List the 3–7 clarifying questions whose answers would most change
the design. Do not answer the questions.

For each question, propose a default. Use "Unresolved — requires
a decision" when choosing a default would be inappropriate.

Return only a JSON array with this structure:
[
  {
    "question": "...",
    "why_it_matters": "...",
    "default_if_unanswered": "..."
  }
]

PRODUCT REQUEST:
""" + json.dumps(args.request, ensure_ascii=False)

        questions = validate_questions(
            json.loads(
                ask(api_key, model, question_prompt, json_mode=True)
            )
        )

        answers = []

        for index, question in enumerate(questions, start=1):
            print(f"\n{index}. {question['question']}")
            print(f"Why it matters: {question['why_it_matters']}")
            print(
                "Proposed default: "
                f"{question['default_if_unanswered']}"
            )

            answer = input(
                "Your answer [Enter accepts the proposed default]: "
            ).strip()

            answers.append({
                "question": question["question"],
                "answer": (
                    answer or question["default_if_unanswered"]
                ),
                "source": (
                    "explicit answer"
                    if answer
                    else "accepted proposed default"
                ),
            })

        spec_prompt = """
Write a technical specification in Markdown using the source data
below.

Include these sections:
1. Goal
2. Users
3. Requirements (numbered)
4. Acceptance criteria
5. Out of scope
6. Data model
7. Open risks and decisions

Rules:
- Base requirements on the supplied request and answers.
- Mark accepted proposed defaults with "(assumption)".
- Mark any additional inference with "(assumption)".
- Keep unresolved answers as open decisions.
- Do not present unconfirmed integrations, budgets, deadlines,
  or compliance obligations as established facts.
- Return the document directly, without an enclosing code fence.

SOURCE DATA:
""" + json.dumps(
            {"request": args.request, "answers": answers},
            ensure_ascii=False,
            indent=2,
        )

        spec = ask(api_key, model, spec_prompt)

        mode = "w" if args.overwrite else "x"
        with args.output.open(mode, encoding="utf-8") as output:
            output.write(spec + "\n")

    except KeyboardInterrupt:
        print("\nCancelled.", file=sys.stderr)
        return 130
    except (
        EOFError,
        OSError,
        ValueError,
        requests.RequestException,
    ) as exc:
        print(f"Could not generate the spec: {exc}", file=sys.stderr)
        return 1

    print(f"\nSaved {args.output}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## Tips

- Include known constraints in your initial request: users, platform, budget, and required integrations.
- If you do not know an answer, enter `Unresolved` instead of accepting a default.
- Review assumptions and acceptance criteria with stakeholders before implementation.
- Requests and answers are sent to the API. Avoid including credentials or confidential information you are not authorized to share.

## Links

- [Gemini 4 Carbon model page and pricing](https://www.cometapi.com/models/google/gemini-4-carbon/?utm_source=google&utm_medium=github&utm_campaign=bom)
- [CometAPI documentation](https://apidoc.cometapi.com)

## License

MIT. Add an MIT `LICENSE` file when publishing this repository.
````
