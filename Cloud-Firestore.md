* data not stored in tables like in SQL databases
* no explicit rules that say all objects have to have certain rules
* no JOINs
* you make separate requests
* in relational databases, we were taught normalization: every piece of data should only exist in one place in your database
* writes are more work, reads will be really fast b/c the data is duplicated in multiple places so it’s easier to retrieve
* horizontally scaling
* data stored in Firebase is typically a JSON tree
* Cloud Firestore is made up of “documents” and “collections”
* Documents consist of key-value pairs called “fields”
* values can be anything, including smaller JSON-looking obj’s called “maps”
* Collections are collections of documents
* value will always be some kind of document
* Collections can only contain documents, nothing else
* Documents can only be <=(?) 1 MB in size, otherwise will need to be broken up
* Document cannot contain another Document directly; they can contain sub-collections that contain other documents, but not documents directly
* Firestore Root can only contain collections
* therefore filepaths will typically look like collection/document/collection/document, etc.

# Tutorials
## [Firebase/Firestore Overview](https://www.youtube.com/watch?v=v_hR4K4auoQData)
## [Cloud Firestore Web Codelab](https://firebase.google.com/codelabs/firestore-web#0)
* includes a walkthrough live demo
## [Firebase Data Modeling Session (example of making a Jeopardy game)](https://youtu.be/i-SP9WeZ5SE)
* for documents, you can make unique Document IDs by typing something like `uid_davideast` for the Document ID (on Firebase Console)
## [Firestore Data Modeling - Five Cool Techniques](https://youtu.be/35RlydUf6xo)
* Firestore databases can in fact represent relational databases
* for many-to-many relationships, it’s good to have the document with the “smaller side” of the relationship actually represent the relationship
* you want to pre-render data so it fits view of your screen
* to create relations, you can use the Document IDs of one document as a ‘tag’ which would go in another Documents field called ‘tags’, type ‘map’, under fields:
* Firestore automatically indexes the keys in the map, which means we can query them w/o any additional info
* You can also form tree-like structures by using `parent` fields like below; this also is an example of creating a composite key:
* you can use a document’s id as a string in the value of another document’s field to form a sort of relationship
* some use cases are: simulating Twitter, get posts of followers, filtering followers
[Integrating Firestore to React app](https://sebhastian.com/react-firestore/)
* data in Firestore is saved as a collection of documents, each holding fields that map to values
* structure of data is similar to JSON (JavaScript Object Notation)
* document can hold many data, collection can hold many documents, and one Firestore database can hold many collections
* there are no server-side JOINs in Firestore
* their [repo](https://github.com/nsebhastian/react-firestore-example) for this project
## [Firebase - Back To Basics](https://www.youtube.com/watch?v=q5J5ho7YUhA&t=324s)
* This tutorial includes deployment and User Auth walkthroughs; User Auth looks very simple using Firebase
* Firebase user gets created in Firebase dashboard on the Firebase Console where it can be managed
* to associate a document with a user, reference their `user.uid` on the document itself, so we can query all the documents with that `user.uid`
* this tutorial covers Firebase functions like `.add()`, `.onSnapshot()`, `serverTimeStamps`
`rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if
          request.time < timestamp.date(2021, 4, 18);
    }
  }
}
`
`service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      //
      // WARNING: These rules are insecure! We will replace them with
      // more secure rules later in the codelab
      //
      allow read, write: if request.auth != null;
    }
  }
}
`