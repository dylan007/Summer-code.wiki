Since most of you are still starting out in the field of Competitive Programming, we decided to put up some pointers for you. First, let's talk about how we should approach a problem. It can be broadly divided into four **important** steps.

**1. _Understanding the problem:_**
Try and figure out the basic logic behind the problem. If you don't understand how it's working, then the best way around it is to write up some random test cases and figure out the logic. This process helps you later to test your code more thoroughly. 

**2. _The Algorithm:_**
Come up with an algorithm. Don't start coding yet. Find cases where your code might be failing. Take care of these cases. This is an iterative process. **Always look for cases you might be missing**. More formally, prove the correctness of the algorithm. Run the algorithm over the test cases that you found in Step 1. This process is generally called a dry run.

 
**3. _Validate Constraints:_**
Once you have an airtight logic, find the runtime of your algorithm. See if it's enough to pass the time limit considering the **worst case**, not the best case. If it isn't, find ways to optimize the code. Most of the times, it's a data structure that helps you out. Most people overlook this step and almost always results in a Time Limit Exceeded. That is not a good use of your time. 


**4. _Code_:**
Write the code. Submit. If it doesn't pass, that means you went wrong in one of the previous steps. Start again at step 1 to check the problem statement and see if you've missed some tiny detail in the question. Then start thinking of possible edge cases where your code might be failing. If there is a timeout error, that shows that you didn't check if the runtime fits in the given constraints. If you still can fix it, sorry. The best way to fix it then is to check the values being computed and see if there are any anomalies. 

Now, let's look at more general points.


Master your language. If you're doing it in C++, learn the stl well. Have the tools you need at your disposal. Learn the different space and time complexities for each data structure. Not knowing the underlying complexities often lead to wasting time on attempting the problem with unnecessary and costly implementations. 


The key to improving yourself is practice. People chose different ways to do this. You can choose a standard platform and sort the problems by the number of people who have solved the problem. Keep solving. The most popular choices are Codeforces and Codechef. If you can't solve a problem even after trying it out a lot, look at the editorials. **Understand** the solution, and then implement it on your own. Look at other people's submissions. Sometimes the red coders have very intriguing solutions to the simplest of problems. 


Start attempting contests. Codechef long contests are really good for beginners. Since this contest runs for ten days, you'll have enough time to research and find the right algorithms for the problems. Once you're confident, you can start attempting short contests on platforms like codeforces, codechef, etc. The most important time of a contest is after the contest. This is when you try solving the problems that you couldn't solve during the contest. This is called up solving. This is a very efficient way of learning new tricks, optimizations, and concepts. 

A few of you have been asking for resources on standard topics. I think [this](https://github.com/lnishan/awesome-competitive-programming) and [this](https://www.codechef.com/certification/prepare) has pretty much everything you need. 