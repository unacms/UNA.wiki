In Agents > Assistants you can create assistants for different purposes to be used in Studio Helpers, Ask AI block and/or Ask AI in live search. Created assistants can be set assigned to different chats in Studio > Agents > Settings > Usage.

## Creating a new assistant

<img width="524" height="546" alt="agents-assistants-add" src="https://github.com/user-attachments/assets/9601ef70-454a-49c6-a124-8b26c24f2329" />

- Name - name of the assistant
- Model - AI model to use 
- Profile - profile to act as assistant representative in the chats
- Description - assistant description, informational for Operators
- Prompt - describe assistance behavior, limitation, etc for AI model

## Assistant actions

<img width="1086" height="244" alt="agents-assistants-actions" src="https://github.com/user-attachments/assets/de046907-954c-43d5-b06d-f742b09d11ff" />

- Chats - all chats created in any of the chats Ask AI block, Live Search or Studio Helper
- Files - additional knowledge for the assistant as files or chat transcripts, files are converted to vector store and stored in OpenAI, you can upload pdf, markdown, txt, and other text format files here, you can also sync files with the vector DB.
- Get codes - HTML embeds to insert somewhere on UNA site, you can use it as a link or button, upon clicking on it users can add additional knowledge for the assistant, for example it can be used by site admins to provide additional knowledge directly from the site.
- Edit - edit assistant, usually you can edit Prompt here to make assistant to behave as needed.
- Delete - delete an assistant.

## Assistant Chats

<img width="1090" height="392" alt="agents-assistants-chats" src="https://github.com/user-attachments/assets/22c0ec28-27b4-4b15-bc2b-175fc5e58469" />

You can manage all assistant's chats here. Also it's possible to add new chats as well. Transient chats are chats which will be deleted daily (if this option enabled). 

### Chat actions
- Chat - open and continue chat
- Store for future usage - it saves conversation transcript as base knowledge for the assistant, it's stored as new json file in Files section of the assistant.
- Edit - rename chat, mostly useful for permanent chats.
- Delete - delete chat, if chat transcript was uploaded as a knowledge for the assistant, it remains untouched.

Example of usage: add new permanent chat where you can add information for the assistant then you can upload chat transcript as new knowledge for the assistant.