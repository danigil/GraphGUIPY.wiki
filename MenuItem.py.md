In this page we will explain the MenuItem class.
This class is comprised of a main "Button", and a list of sub-buttons.
We use this class in order to make the creation of all the buttons "click_listener" that controlled by click/hover the button with the mouse.
In this class, every "menuItem" have the main button that perform the main actions: Save_graph, Edit_graph, Load_graph, Algorithms.
The check_rect is a rect2D that help's as to know if the mouse pos is in the rect of all buttons that above the main one, and so the menu of buttons stay open until the pos isn't in the rect2D. 