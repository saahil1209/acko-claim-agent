# Components map

```mermaid
flowchart LR
  C[Caller<br/>phone or web] <--> B[Bolna<br/>runs the call]
  B --> S[Speech to text<br/>Sarvam saaras:v4]
  S --> L[Language model<br/>gpt-5.4-mini + prompt]
  L --> T[Text to speech<br/>Sarvam bulbul:v4-flash]
  T --> B
  L <--> V[verify_policy]
  L <--> G[get_claim_status]
  L <--> F[file_claim]
  V <--> A[(Mesa Sandbox API<br/>mock policies and claims)]
  G <--> A
  F <--> A
  L --> X[Transfer Call<br/>human colleague]
```

| Part | Job | If it fails |
|---|---|---|
| Bolna | Runs the call and connects every part | The call ends |
| Speech to text | Turns speech into text in Hindi and English | Asha asks again, then offers a colleague |
| Language model and prompt | Decides what to say and which tool to use | The prompt's rules limit what she may say or do |
| Text to speech | Speaks the reply | The caller hears nothing |
| `verify_policy` | Checks policy number and date of birth | Two failed checks lead to a transfer |
| `get_claim_status` | Reads one claim | Two not-found results lead to a transfer |
| `file_claim` | Registers a claim after a clear yes | After a timeout she never files again and transfers |
| Transfer Call | Passes the call to a person | She apologises and asks the caller to ring back |
