### Interface _IGeminiAI_ 

This interface provides machine-generated text capabilities based on the _Gemini AI API_. Questions can be posted to the AI and, if required, accompanied by images, documents, video or audio to which the questions relate. 

The Interface method `IGeminiAI.GenerateContentByPromptSynchronous` generates text content as a response based on the provided simple text prompt containing the question. Use this blocking function not in the main thread of a GUI application but in threads, services or console applications. The function returns the [IGeminiAIResponse](FB4D-Reference-IGeminiAIResponse) interface that represents the AI's response.

`function GenerateContentByPromptSynchronous(const Prompt: string): IGeminiAIResponse`

The Interface method `IGeminiAI.GenerateContentbyPrompt` is the asynchronous and non-blocking variant of the above method and can be safely used in GUI applications within the mainform thread. The response is returned with a delay by the callback method OnResponse. For this purpose, firstly write a method `OnGeminiGenContent` with the following signature in your form class:
```
procedure OnGeminiGenContent(Response: IGeminiAIResponse);
```
As next, call the method `GenerateContentbyPrompt` and handover the prompt together with a reference to your call back method.

```
procedure GenerateContentbyPrompt(const Prompt: string;
   OnGeminiGenContent: TOnGeminiGenContent);
```

More information comming soon.
