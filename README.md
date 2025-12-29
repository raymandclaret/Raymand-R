


## Algorithm: Last Minute Chatbot using Streamlit and Groq API

### Step 1: Import Required Libraries

* Import `os` to work with environment variables.
* Import `streamlit` to create the web-based chatbot interface.
* Import `Groq` to connect with the Groq LLM API.
* Import `load_dotenv` to load API keys from the `.env` file.



### Step 2: Load Environment Variables

* Call `load_dotenv()` to load the Groq API key stored in the `.env` file.
* This keeps sensitive information secure.



### Step 3: Initialize Groq Client

* Create an instance of the `Groq` client.
* This client is used to send user messages and receive responses from the AI model.



### Step 4: Configure Streamlit Page

* Set the page title and icon using `st.set_page_config()`.
* Display the chatbot title using `st.title()`.



### Step 5: Initialize Chat History

* Check if `messages` exists in `st.session_state`.
* If not, initialize it as an empty list.
* This list stores all user and assistant messages to maintain conversation history.



### Step 6: Display Previous Chat Messages

* Loop through `st.session_state.messages`.
* Display each message using `st.chat_message()` based on its role (`user` or `assistant`).



### Step 7: Accept User Input

* Use `st.chat_input()` to take input from the user.
* When the user submits a message:

  * Store it in the session state.
  * Display the message in the chat interface.



### Step 8: Generate AI Response

* Send the full chat history to the Groq API using `client.chat.completions.create()`.
* Specify:

  * Model name (`llama-3.1-8b-instant`)
  * Temperature, token limit, and other parameters.



### Step 9: Extract and Display Response

* Extract the assistant’s reply from the API response.
* Display it in the chat window.
* Save the assistant response to the session state.


### Step 10: Handle Errors

* Use a `try-except` block to catch errors.
* Display an error message using `st.error()` if something goes wrong.


## Output

* A real-time chatbot web application.
* Maintains conversation history.
* Responds instantly using Groq’s LLM.


