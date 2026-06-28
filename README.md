# Learnings

## Widget Separation Best Practice
A key learning from this project is the importance of separating static widgets from frequently re-rendering widgets. This separation avoids redundant rebuilds and improves overall performance.

## Understanding Flutter's Three Trees
Flutter's architecture consists of three interconnected trees:
- **Widget Tree**: The declarative blueprint of the UI
- **Element Tree**: The runtime representation and state management layer
- **RenderObject Tree**: The actual rendering layer responsible for layout and painting