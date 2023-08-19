## Representation of `user` – `community` relations in Firebase

"Community snippets" - subdocuments in `user` documents, representing communities the user has joined with minimum needed info inside.

<img width="1101" alt="image" src="https://github.com/hazadus/next-bredit/assets/6420045/f3c0a0d3-10b3-49c4-8068-7064205f0713">

To add user to a community, we create a new document in `users/${user.uid}/communitySnippets` collection. The `id` of the document must be community name (it is equal to it's id).

To remove user from a community, we should delete the document described above from user's `communitySnippets` collection.