# TASK MANAGER — DECOMPOSITION

## User is not logged in
1. Home Page
   1.1 Logo
   1.2 [Create] button.     // redirect on Login Form
   1.3 [Log in] button.

2. Login Page (/login)
   2.1 Login Form
       2.1.1 'Email' input field.
       2.1.2 'Password' input field.
       2.1.3 [Login] button.
       2.1.4 "Sign Up" link.

3. Sign Up Page (/register)
   3.1 Sign Up Form
       3.1.1 "Create an account" form title.
       3.1.2 "Fill out the registration form" subtitle.
       3.1.3 "Name" input field.
       3.1.4 "Email" input field.
       3.1.5 "Password" input field.
       3.1.6 "Confirm password" input field.
       3.1.7 [Sign Up] button.
       3.1.8 "Already have an account? Log in" link.

## User is logged in

  ## States: Empty (0 boards)

  1.  Home Page
      1.1 Logo.
      1.2 [Create] button.     // if user doesn't have board, [Create] button open -> 2.1 (Create Board modal window) 
      1.3 [Log out] button.
    
  2.  Boards Page
      2.1 Create Board modal window (/boards/create)      // opens automatically, if the user doesn't have any boards
          2.1.1 "Create Board" name of modal window.
          2.1.2 "X" close button.
          2.1.3 "Create Board" form heading.
          2.1.4 "BoardName" input field.
          2.1.5 "Description" textarea.
          2.1.6 [Submit] button.

  ## Populated (≥1 board)

  1.  Home Page
      1.1 Logo.
      1.2 [Create] button.     // open "Create Board modal window"
      1.3 [Log out] button.

  2.  Boards Page (/boards)
      2.1 Board card.
          2.1.1 Board title.
          2.1.2 Board description.
          2.1.3 View / Info icon (eye).
          2.1.4 Edit icon (pencil).
          2.1.5 Tasks / Kanban icon (folder).
          2.1.6 Delete icon (trash).

  3.  Board Info Page (/boards/:boardId)
      3.1 "Board Info" heading.
      3.2 BoardName.
      3.3 BoardDescription.
      3.4 BoardId.
      3.5 AuthorId..
      3.6 [Edit Board] button.
      3.7 [Delete Board] button.
      3.8 [Back] button.
      3.9 [Open Tasks] button.
      3.10 Board card.

  4.  Edit Board Page (/boards/:boardId/edit)
      4.1 Form for editing board.
          4.1.1 "Edit board" heading.
          4.1.2 "BoardName" input field.
          4.1.3 "Description" textarea.
          4.1.4 [Submit] button. 
      4.2 Board card.

  5.  Board Tasks / Kanban Page (/boards/:boardId/tasks)
      5.1 Empty Board Tasks
          5.1.1 "Came Back" link.
          5.2.1 Kanban columns.
                5.2.1.1 Todos.
                5.2.1.2 In Progress.
                5.2.1.3 Done.
          5.3.1 Board card.
          5.4.1 Create Task modal (/boards/:boardId/tasks/create)     // opens automatically, 
                                                                      // if the user's board doesn't have any tasks
                5.4.1.1 "Create Task" modal title.
                        5.4.1.1.1 [×] close button.
                        5.4.1.1.2 "Create task" form heading.
                        5.4.1.1.3 "TaskTitle" input field.
                        5.4.1.1.4 "TaskDescription" textarea.
                        5.4.1.1.5 "Board" select.
                        5.4.1.1.6 "TaskWorkflow" select.
                        5.4.1.1.7 [Create Task] button.

      5.2 The Board contains Tasks.
          5.2.1 "Came Back" link.
          5.2.2 Kanban columns.
                5.2.2.1 Todos. 
                        5.2.2.1.1 Card of task.
                                  5.2.2.1.1.1 Task title.
                                  5.2.2.1.1.2 Task description.
                                  5.2.2.1.1.3 View task / Info icon (eye).
                                  5.2.2.1.1.4 Edit task icon (pencil).
                                  5.2.2.1.1.5 Comment task icon (message).
                                  5.2.2.1.1.6 Delete task icon (trash).
                                  5.2.2.1.1.7 Right arrow.
                5.2.2.2 In Progress
                        5.2.2.2.1 Card of task
                                  5.2.2.2.1.1 Left arrow.
                                  5.2.2.2.1.2 Task title.
                                  5.2.2.2.1.3 Task description.
                                  5.2.2.2.1.4 View task / Info icon (eye).
                                  5.2.2.2.1.5 Edit task icon (pencil).
                                  5.2.2.2.1.6 Comment task icon (message).
                                  5.2.2.2.1.7 Delete task icon (trash).
                                  5.2.2.2.1.8 Right arrow.
                5.2.2.3 Done
                        5.2.2.3.1 Card of task
                                  5.2.2.3.1.1 Left arrow.
                                  5.2.2.3.1.2 Task title.
                                  5.2.2.3.1.3 Task description.
                                  5.2.2.3.1.4 View task / Info icon (eye).
                                  5.2.2.3.1.5 Edit task icon (pencil).
                                  5.2.2.3.1.6 Comment task icon (message).
                                  5.2.2.3.1.7 Delete task icon (trash).
      5.2.3 Board card.

  6.  Task Info Page (/tasks/:taskId)
      6.1 Task Info board.
          6.1.1 "Task Info" heading.
          6.1.2 TaskTitle.
          6.1.3 TaskWorkflow.
          6.1.4 TaskDescription.
          6.1.5 [Edit task] button.
          6.1.6 [Add comment] button.
          6.1.7 [Delete Task] button.
          6.1.8 [Back] button.

  7.  Edit Task Page (/tasks/:taskId/edit)
      7.1 Edit Form
          7.1.1 "Edit task" heading.
          7.1.2 "TaskTitle" input field.
          7.1.3 "TaskDescription" textarea.
          7.1.4 [Save] button.
      7.2 Task Info board.
          7.2.1 "Task Info" heading.
          7.2.2 TaskTitle.
          7.2.3 TaskWorkflow.
          7.2.4 TaskDescription.
          7.2.5 [Edit task] button.
          7.2.6 [Add comment] button.
          7.2.7 [Delete Task] button.
          7.2.8 [Back] button.

  8.  Task Comments (/tasks/:taskId/comments)
      8.1 "you on comments page" placeholder text.
      8.2 "you on comments List" comments list placeholder.
      8.3 Task Info board.
          8.3.1 "Task Info" heading.
          8.3.2 TaskTitle.
          8.3.3 TaskWorkflow.
          8.3.4 TaskDescription.
          8.3.5 [Edit Task] button.
          8.3.6 [Add Comment] button.
          8.3.7 [Delete Task] button. 
          8.3.8 [Back] button.

  9.  Delete confirmation popover
      9.1 Warning icon (!).
      9.2 Title ("Delete Board?" / "Delete task?").
      9.3 Confirmation message.
      9.4 [No] button.
      9.5 [Yes] button.

  10. Create Comment modal (/tasks/:taskId/comments/create)
    10.1 "Create Coment" modal title (typo; expected "Create Comment").
    10.2 [×] close button.
    10.3 "Create Comment" form heading.
    10.4 "CommentMessage" textarea.
    10.5 [Submit] button.
