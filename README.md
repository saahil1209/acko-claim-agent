# Asha: a voice agent for Acko motor claims

Asha answers the inbound motor claim call in English, Hindi and Marathi. Marathi has been tested for two turns on one voice call. She verifies the caller, registers a new claim or gives the status of an existing one, and hands over to a person when she should.

Student project for Mesa MRS #4 by Saahil Bathija (MS11461, Section A). It uses a mock API and mock data and is not affiliated with Acko.

## What she does

1. Says she is an AI assistant and asks for the policy number and date of birth.
2. Checks both with `verify_policy`. Nothing is shared until they match.
3. New claim: asks if anyone is hurt, collects the date, place and what happened, reads everything back, and files only after a clear yes.
4. Existing claim: checks that the claim belongs to this policy, then gives the status, next step and pending documents.
5. Transfers to a person for an injury, a dispute, two failed checks, a tool failure, or when the caller asks.

She never gives an amount, an approval or an opinion on fault.

## What is in this repo

| Path | What it is |
|---|---|
| `agent/prompt.md` | The system prompt in use |
| `agent/prompt-v1.md` to `agent/prompt-v3.md` | Earlier versions |
| `agent/welcome.md` | Welcome messages in English, Hindi and Marathi |
| `agent/transfer.md` | Setup for the Transfer Call tool |
| `agent/tools/*.json` | The three API tools, without the key |
| `evals/eval-set.md` | 25 tests, with results and failed runs |
| `docs/components-map.md` | How the parts connect |
| `one-pager/` | One-page summary with the prompt, tools and test log |

## Settings in Bolna

| Part | Setting |
|---|---|
| Agent ID | `77f70f2b-f9b7-4ba6-9e83-4cd3ecb82f8b` |
| Speech to text | Sarvam `saaras:v4` |
| Language model | OpenAI `gpt-5.4-mini`, temperature 1, max tokens 300, reasoning effort none |
| Text to speech | Sarvam `bulbul:v4-flash`, female |
| Call limits | Hang up after 20 s of silence, 480 s maximum |

## Set it up

1. Create an agent in Bolna with the settings above.
2. Paste in `agent/prompt.md` and the messages from `agent/welcome.md`.
3. Add each file in `agent/tools/` as a custom function. Replace `${MESA_CLASS_KEY}` with your own key inside Bolna only.
4. Add the Transfer Call tool from `agent/transfer.md` with your own phone number.
5. Run the tests in `evals/eval-set.md`.

Never commit a key. `.env` and `agent/paste/` are ignored by git.

## Test results

See `evals/eval-set.md`. Results marked "chat" were run in Bolna Chat, not on a voice call. Transfer works only on a real phone call.

## Known limits

- The photo link by Telegram is not built. The class API has no endpoint for it.
- The transfer to a person is set up but has not been tested on a live call.
- 12 of the 25 tests have not been run yet.
- Date of birth is a weak identity check. A real launch needs a second one, such as a code sent to the registered mobile.
- There is no duplicate-claim check beyond the rule never to file the same incident twice.
