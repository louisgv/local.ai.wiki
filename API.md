When loading a model in local.ai, a server is initialized (by default on port ```8000```) which can act as a text completion endpoint, mirroring closely that which is provided by OpenAI's own completion API. This allows you to send and receive responses from an LLM in external applications or tools.

The current available API are:

- `POST` `/completions`: Similar to the instruct completion API, supports only streaming SSE request. See <https://github.com/louisgv/local.ai/issues/75>

## Configurable parameters

Responses from local.ai's completion API can adjusted using the below parameters:

* **prompt** *The prompt, including template, of what is to be completed/answered by the model. To add a new line in your prompt, use `\\n`.*

* **sampler** *A string which controls selection of the most likely token.*

* **stream** *Specifies whether to stream the response back in chunks or to receive the complete response at once. When set to "true", the response will be streamed as a series of messages, each containing a partial completion.*

* **max_tokens** *Specifies the maximum number of tokens used in the response, controlling its length. The model will stop generating tokens once this limit is reached, even if the completion is not finished.*

* **seed** *An optional seed value used to generate pseudo-random numbers in the model. Providing the same seed will produce the same completion result, allowing for reproducibility.*

* **temperature** *Controls the randomness of the model's output. A higher temperature value (e.g., 0.8) makes the output more diverse and creative, while a lower value (e.g., 0.2) makes it more focused and deterministic.*

* **top_k** *Controls the number of top tokens to consider during sampling. It restricts the sampling pool to the top k tokens based on their probabilities. A smaller value generates more focused and deterministic responses.*

* **top_p** *Limits the sampling to the cumulative probability until it exceeds the specified threshold. The pool of tokens is dynamically determined, allowing for more coherent responses with varied lengths.*

* **frequency_penalty** *Specifies a penalty factor to discourage the model from repeating the same tokens. A higher penalty value (e.g., 0.8) reduces the likelihood of repetitive completions.*

* **presence_penalty** *Specifies a penalty factor to discourage the model from focusing on specific words or phrases. It encourages the model to explore alternative completions and generate more diverse responses.*

* **stop_sequences** *A list of sequences that, when encountered, will immediately stop the generation of tokens in the completion. The model will not produce any tokens beyond the stop sequences.*

* **stop** *Should provide the same function as the 'stop_sequences' option.*

Aside from the prompt, you don't have to specify a value for every parameter listed above.

## Basic request example

A request to local.ai's API is sent through a JSON payload, and handled as a standard SSE (server-sent events) transaction. Below is an example request to the API using `cURL` in a terminal window:

```bash
curl http://localhost:8000/completions \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "You are a helpful assistant who helps answer questions with friendly answers.\\n<human>: Hey can you help me?\\n<bot>: ",
    "max_tokens": 32,
    "temperature": 0.6
  }'
```

## Real world examples

### 'Bafchat' (Kotlin)
An excerpt of Kotlin code from a Minecraft mod which provides an in-game method of interfacing with local.ai's API. The code below represents a function for sending a request to the API, as well as processing the response.

```kotlin
object Bafmod3Sender {
    fun sendToAIChatbot(message: String) {
        Bafmod3Deliver.sendChatMessage(message, Bafmod3Deliver.MessageType.USER_MESSAGE) // Call sendChatMessage() before sending the message to the API

        val configJson = Bafmod3ConfigHandler.getConfigJson()
        val apiUrl = configJson.getAsJsonPrimitive("apiUrl")?.asString
        val prompt = configJson.getAsJsonPrimitive("prompt")?.asString
        val stream = configJson.getAsJsonPrimitive("stream")?.asBoolean
        val maxTokens = configJson.getAsJsonPrimitive("max_tokens")?.asInt
        val temperature = configJson.getAsJsonPrimitive("temperature")?.asDouble
        val topP = configJson.getAsJsonPrimitive("top_p")?.asDouble

        if (apiUrl == null) {
            Bafmod3Deliver.sendChatMessage("apiUrl not found in the config file", Bafmod3Deliver.MessageType.BAFCHAT_MESSAGE)
            return
        }

        if (prompt == null) {
            Bafmod3Deliver.sendChatMessage("prompt not found in the config file", Bafmod3Deliver.MessageType.BAFCHAT_MESSAGE)
            return
        }

        val formattedPrompt = prompt.replace("{{message}}", message)
        println("Formatted Prompt: $formattedPrompt")

        GlobalScope.launch(Dispatchers.IO) {
            val url = URL(apiUrl)
            val connection = url.openConnection() as HttpURLConnection
            connection.requestMethod = "POST"
            connection.doOutput = true

            val postData = """
                {
                    "prompt": "$formattedPrompt",
                    "stream": $stream,
                    "max_tokens": $maxTokens,
                    "temperature": $temperature,
                    "top_p": $topP
                }
            """.trimIndent()

            val postDataBytes = postData.toByteArray(StandardCharsets.UTF_8)
            connection.setRequestProperty("Content-Type", "application/json; charset=utf-8")
            connection.setRequestProperty("Content-Length", postDataBytes.size.toString())

            val outputStream = DataOutputStream(connection.outputStream)
            outputStream.write(postDataBytes)
            outputStream.flush()
            outputStream.close()

            val responseCode = connection.responseCode
            if (responseCode == HttpURLConnection.HTTP_OK) {
                val responseStringBuilder = StringBuilder()

                val reader = BufferedReader(InputStreamReader(connection.inputStream))
                var line: String? = reader.readLine()

                while (line != null) {
                    if (line.startsWith("data: ")) {
                        val responseData = line.substring("data: ".length)
                        println("Received response data: $responseData")

                        if (responseData == "[DONE]") {
                            // Handle the completion of the response stream
                            break
                        }

                        try {
                            val jsonResponse = JsonParser.parseString(responseData).asJsonObject
                            val choicesArray = jsonResponse.getAsJsonArray("choices")

                            if (choicesArray != null && choicesArray.size() > 0) {
                                val choice = choicesArray[0].asJsonObject
                                val choiceText = choice.getAsJsonPrimitive("text").asString
                                responseStringBuilder.append(choiceText).append("")
                            }
                        } catch (e: Exception) {
                            Bafmod3Deliver.sendChatMessage("Error processing the API response: ${e.message}", Bafmod3Deliver.MessageType.BAFCHAT_MESSAGE)
                        }
                    }

                    line = reader.readLine()
                }

                reader.close()

                val responseString = responseStringBuilder.toString()
                println("Response: $responseString")

                Bafmod3Deliver.sendChatMessage(responseString, Bafmod3Deliver.MessageType.RESPONSE_MESSAGE)

                println("Message successfully sent to the API.")
            } else {
                Bafmod3Deliver.sendChatMessage("Failed to send the message. Response code: $responseCode", Bafmod3Deliver.MessageType.BAFCHAT_MESSAGE)
                // Handle the error if needed
            }

            connection.disconnect()
        }
    }
}
```
