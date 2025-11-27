**Jeopardy Game**

Members: 
Isaiah Rambhajan - 816032612

Satyam Mahadeo - 812000199


This simulates the Jeopardy Game in Java

**Design Patterns Used:**

The Observer Pattern (Behavioral Pattern) was chosen since it is best suited for establishing one-to-many dependencies between objects. It was utilized to automatically notify and update multiple objects based on certain changes or choices made by one object which ensured timely notifications and can synchronize actions accordingly. Observer Pattern: Used for GameEventLogPublisher, GameObserver, OutputEventLogger, and CsvEventLogger

The Command Pattern (Behavioral Pattern) was chosen since it encapsulates requests as objects, allowing for queuing of requests as well as logging of requests. Command Pattern: Used as Action interface with ChooseQuestionAction, AnswerQuestionAction and CheckQuestionAction.

The Strategy Pattern (Behavioral Pattern) was used since one object's behavior needed to be altered at runtime by sub-objects (or its subclasses). It also adhered to the SOLID principles namely Open/Closed Principle and Single Responsibility Principle. Strategy Pattern: Used FileFormatStrategy interface with CsvFormatStrategy, JsonFormatStrategy and XmlFormatStrategy

Careful attention was paid to adhere to SOLID principles when deciding and utilizing the design patterns.

**Implementation **
- Navigate to "Main.java"
- To play the game, first begin by clicking the "RUN" button on the top right hand side of the API (looks like a play button)
- Next, enter the path of the question file as prompted in the terminal
- Next, enter the number of players and their names 
- Follow through the questions by answering as prompted
- Type "QUIT" at any time to exit the game before it ends.

Testing was done on some key aspects of the program, namely on the GameEvent which encompasses how the game functions with the players and questions alike. Another key feature which was tested was the csv import. The tests were conducted to ensure data validity and a smooth flow of the game.


AI was utilized to understand how to load data from the different file types : csv, xml and json. On typing code into VSCode, the predictive text feature (IntelliSense) automatically generated code snippets, some of which were kept, altered or not used altogether. 


**Model Diagram: **
[Jeopardy_Project.drawio-1.pdf](https://github.com/user-attachments/files/23784065/Jeopardy_Project.drawio-1.pdf)

Demo Video: Please see attached file in submission

