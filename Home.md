There are 3 types of rendering in react.
Shallow rendering for testing a line of html
static converts the jsx to static html (Whatever that means?) and then analyzes the results. I think that means that it turns jsx into html and then checks it to see if is syntactically and character for character correct.

full rendering is where you test something that needs full access to the dom, therfore you have to either compare your test with an actual browser or mock the dom. (I think)

A snapshot is where you compare the dom at a set of specifications to the desired result at the same specs, and then you can change them ie screen width, so if you have a break point you would ecpext the page to change, and you would then compare it with the applicable snapshot.


