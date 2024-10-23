### Interface _IGeminiAIResponse_ 

This interface contains the result of a content request of Gemini AI. 

The following methods allows to acces the details of the result:

```
  function FormatedJSON: string
```
This method returns the formated JSON string that was returned by Gemini AI Api.

```
  function NumberOfResults: integer
```
This method returns the number of candidates in the result. Currently (October 24) only one candidate is returned at a time, but this may change in the future.


 