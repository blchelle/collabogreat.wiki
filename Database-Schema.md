# Overview
CollaboGreat uses the popup NoSQL Database MongoDB. When designing a NoSQL Database Schema, the following must be considered.
1. What entities does the app have?
2. What is the purpose of each entity? What does it do?
3. How do the entities relate to one another?
4. Based on the entities and their relationships, what collections should be created?
5. Based on the created collections, what fields should each collection have?
6. Based on the schema described above, go through some common use cases to see if anything can be improved.

## What entities does the app have?
#### User
A user is an authenticated personnel.

#### Project
A Project is a large task to be completed over the course of weeks, months or years.

#### Ticket
A Ticket is a smaller task that contributes to the overall completion of a project.

#### Board
A Board is an organizational space within a project used to visualize where tickets are in their respective life cycles.

#### Role
A Role is a level of authorization within a Project that grants users different permissions

#### Permission
A Permission is an action that requires a certain level of authorization to attempt

## What are the requirements of each entity?
#### User
* Must have a name.
* Must have an email address.
* Can have an image.
* Can have a bio.
* Can belong to projects.
* Can have a list of projects they've been invited to join.
* Can be assigned tickets in the projects they belong to.
* Must have a role in each project they belong to.
* Must have an id from exactly one of the three auth providers (Facebook, Google, Github)

#### Project
* Must have a name/title.
* Can have a description.
* Must have members (at least one), all of which have defined roles within the project.
* Must know all of the roles being used for the project.
* Must know all the tickets for the project.
* Must have exactly 1 board. No more no less.

#### Tickets
* Must have a name/title.
* Can have a  description
* Must have an assignee.
* Must have a project.

#### Board
* Must have stages with titles (at least one).

#### Role
* Must have a title
* Must have a set of defined permissions
* Must know if the role is generalized or customized

#### Permission
* Must have a title
* Can have a description

## Relationships

#### Users & Projects
A single user can belong to multiple projects and a single project can have multiple users. It will be important to know which Project(s) a user belongs to as well as which User(s) a Project has.

* Relationship Type: MANY to MANY.
* Read/Write Ratio: High, users will infrequently join/leave projects and projects will infrequently add/remove users
* Data Closeness: Datasets frequently need to be queried independently.

**Conclusion: Two way referencing should be used**

#### Users & Tickets
A single user can be assigned multiple tickets, but a single ticket can only be assigned to one user. It will be important to know which Ticket(s) a User has been assigned as well as which User a Ticket has been assigned to.

* Relationship Type: 1 to MANY.
* Read/Write Ratio:  Low, users will frequently be checking off tasks and moving between tickets between stages.
* Data Closeness: Datasets frequently need to be queried on their own.

**Conclusion: Tickets should reference the User (Parent Referencing)**

#### Projects & Boards
A single Project will only have 1 Board and a single Board will only belong to 1 Project.

* Relationship Type: 1 to 1.
* Read/Write Ratio: High, the structure of the board itself will rarely change.
* Data Closeness: The Datasets will frequently be queried together.

**Conclusion: A Board should be embedded in a Project**

#### Projects & Tickets
A single Project can have many Tickets, but a single Ticket will only ever belong to 1 Project. It will be important to know which tickets a Project has, and also which Project a Ticket belongs to.

* Relationship Type: 1 to MANY.
* Read/Write Ratio: Low, Tickets will often be written to.
* Data Closeness: The datasets will frequently be queried together.

**Conclusion: Tickets should reference the Project (Parent Referencing)**

#### Roles & Permissions
A single Role can have many Permissions and a Single Permission can be used in many Roles. It will be important to know all the Permissions a Role has, but it will be completely irrelevant which Roles a Permission is used in

* Relationship Type: MANY to MANY
* Read/Write Ratio: High
* Data Closeness Datasets are closely related

**Conclusion: Roles should reference Permissions**

## Collections
From the above entities and relationships, the following set of collections seems logical

#### User
```js
{
    name: String,
    email: String,
    image: URL,
    bio: String,
    projectInvites: ProjectId[],
    projects: ProjectId[],
    googleId?: String | Null,
    facebookId?: String | Null,
    githubId?: String | Null
}
```

#### Project
```js
{
    title: String,
    description: String,
    members: [UserId, RoleId][] // An array of user id and role id tuples,
    board: Board // Embedded sub-document
}
```

#### Ticket
```js
{
    title: String,
    description: String,
    project: ProjectId,
    user: UserId,
    status: String
}
```

#### Role
```js
{
    title: String,
    permissions: PermissionId[],
    isDefault: Boolean
}
```

#### Permission
```js
{
    title: String
    description: String
    permissionId: PermissionId
}
```

## Use Cases
The below use cases will provide skeleton implementations for the queries and logic that need to be performed in order to achieve common actions within the app.

#### UC 1: How does a user sign in / sign up?
1. When the user signs in, they will do so through OAuth with either Google, Facebook, or GitHub.
2. After they authenticate with their OAuth, they will get an id back from their provider.
3. We use this id to query the database for users with that id for that provider 
```typescript
// 'provider' is a string containing 'google', 'facebook', or 'github'
// 'profile.id' is the id from the provider
if (await User.findOne({[`${provier}Id`]: profile.id}) {
    // User already has an account
}
else {
    // User needs to create an account
}
```
4. If the id exists in the database, sign in the user
5. If the id does not exist in the database
    1. Confirm that the email associated with the user's OAuth Account is not taken in the DB. Send an error and return if it is
    2. Create a new entry in the User collection for the new user.

#### UC 2: Creating a Project
1. When a user creates a project they will be required to give the following info.
    * Title
    * Description (optional)
    * Members (The creator will be a member by default)
**Transaction Start**
2. Create a document in the Project collection with the information provided by the user.
3. Update the user document so that the ProjectId is added to the projects field.
4. Updates the documents of the remaining user members so that ProjectId is added to the project invites field.
**Transaction End**

#### UC 3: Accepting a Project Invitation
1. To accept a project invitation, users must have that project id in their projectInvites field.
2. Upon accepting the invite, the projectId will move from the projectInvites field to the project field.

#### UC 4: Deleting a User
1. When we delete a user we have to keep in mind all the things that may be referencing the user's id (Projects, Tasks)
**Transaction Start**
2. Remove the user's Id from each of the projects that reference the user
3. Remove the user's Id from each of the tasks that reference the user
4. Delete the user document
**Transaction Complete**

#### UC 5: Deleting a Project
1. When we delete a project we have to keep in mind all the things that may be referencing the projects id (Users, Tasks)
**Transaction Start**
2. Remove the project's Id from each of the users that reference the projects
3. Remove the project's Id from each of the tasks that reference the project
4. Delete the project document
**Transaction Complete**

#### UC 6: Creating a Task
1. When we create a task, the user must give the following information
    * A title for the task
    * A description for the task (optional but recommended)
    * The project that the task will be for, users can only create tasks for projects that they are part of and permission within the project to do so
    * The user that will be assigned to the task, only users from the project can be assigned to the task
2. The task will initialize its status to the name of the first stage in the project's board.
3. Insert a document into the tasks collection with the information from above

#### UC 7: Deleting a Task
1. When we delete a task, we know that nothing is going to be referencing the task
2. Remove the document from the tasks collection

#### UC 8: Modifying a Task
1. Modifying a task could involve changing its title or it could be as simple as moving the task between stages.
2. Simply change the modified fields in the task's document.

#### UC 9: Check if a User has Permission
1. Various actions within a project will require the user's to have some level of permission (Creating a Task, Deleting a Task, Removing Members, etc...)
2. Check the project document to determine the user's role within the project
3. Check the role document to check the permissions that that role has within the project