Note: this is emphatically not the right way to solve this problem. The recursive solution didn't occur to me until after I came up with this one, but I think there's some value in leaving it up here as a reminder of my thought process.

It's worth looking at 4clojure to see exactly what I was trying to do. (http://www.4clojure.com/problem/79) We have a triangle of n steps, and the m-th step has m elements, each one a number. We go down the triangle along some path, summing the numbers we cross, and we try to minimize the sum. 

Notice that minimizing at each step does not necessarily give you the absolute minimum -there could be a barrier of high numbers between the starting point and a region of very low numbers. The second example on 4clojure is like this.

I noticed that at each step, I had 2 choices for the next number. Each step of the triangle is a vector, and if I sit at index i on one step, then I can move to index i or index (+ i 1) on the next step down. I represented each path as a binary number: 0 represents a choice to move to index i at a given step, and 1 represents a choice to move to the right.

Once I had the binary representation of paths, I used the min function. If there's a clever way to do this, I didn't see it.