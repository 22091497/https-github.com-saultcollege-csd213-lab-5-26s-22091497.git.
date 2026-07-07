# Lab 5 Reflections & Assessment

## Assessment Question 1
**Why is using an AbortController important when implementing a search-as-you-type feature? What specific bug or unwanted behavior does it prevent?**
It prevents race conditions. Because network requests are asynchronous and take unpredictable amounts of time, an older keystroke's search request might resolve after a newer one. This causes outdated results to overwrite the newer, correct data on screen. AbortController safely terminates outdated requests.

## Assessment Question 2
**How does the browser inspector's Network tab visually indicate that a Fetch request was aborted?**
The status column changes from 200 OK to "(canceled)" or "NS_BINDING_ABORTED". The request row turns red or grey, and the waterfall timeline cuts off abruptly before completion.

## Learning Reflection
In this lab, I learnt how to move beyond basic GET requests and properly structure POST requests with url-encoded headers and payloads. I also learnt how to manage asynchronous request lifecycles using JavaScript's AbortController.