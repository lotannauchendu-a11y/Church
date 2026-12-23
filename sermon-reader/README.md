# Sermon read-through

A one-page app: open a manuscript (Word, PDF, text, or Google Docs), hear it read aloud, and speak changes as you listen.

`index.html` is the whole app. It is published as a Claude artifact, which supplies the voice, dictation, editing, private storage and Google Drive access (`tts`, `dictation`, `speech`, `sample`, `db`, `user`, `downloads`, `mcp`). Opened outside Claude it falls back to the browser's own voice and local storage, and spoken changes are kept as notes.
