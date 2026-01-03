**10,20,30,40,50,60,70,80,90,100,110,120,130,140,150,160,170,180,190,200,**

**=== Code Execution Successful ===**



**i=10**

**while i <= 200:**

    **print(i,end = ",")**

    **i = i+10**

    

**==========================================================================**



**a = \[]**

**for i in range(1,5):**

    **num = int(input("enter numbers" + str(i)))**

    **a.append(num)**

    **sum = 0**

    **for j in a:**

        **sum = sum + j**

    **print(sum)**    

**print(a)**    

**print(sum/i)**



**Program to read numbers from user and find their sum and avg**



**=============================================================================**



**week: 1**

**day: 1**

**day: 2**

**day: 3**

**week: 2**

**day: 1**

**day: 2**

**day: 3**



**=== Code Execution Successful ===**



**for i in range(1,3):**

    **print("week:",i)**

    **for j in range(1,4):**

        **print("day:",j)**



**===============================================================================**



* **print first ten natural number in reverse order:**



**i = 10**

**while i >= 1:**

    **print(i)**

    **i = i-1**



**o/p: 10 to 1**



**=================================================================================**

* **factorial of given number:**



**number = 5**

**fact = 1**

**while(number>0):**

    **fact = fact\*number**

    **number = number-1**

**print(fact)**    

    

 	**(or)**



**number = 5**

**fact = 1**

**for i in range(1,number+1):**

    **fact = fact\*i**

**print(fact)**  





**==================================================================================**



**# find simple interest**



**def simple\_interest(a,b,c):**

    **return a\*b\*c/100**

    

**result = simple\_interest(50000,2,5)**

**print(result)**



**==================================================================================**



**# find given number is prime number or not**



**number = int(input("enter number to find prime number or not: "))**

**count = 0**

**for i in range(1,number+1):**

    **if number % i == 0:**

        **count = count + 1**

**if count == 2:**

    **print("prime number")**

**else:**

    **print("not a prime number")**



**==================================================================================**

**# adding three numbers**



**add = lambda x,y,z: x+y+z**

**print(add(5,2,3))**

**(or)**

**# adding three numbers**

**add = sum(\[2,3,5])**

**print(add)**



**=================================================================================**



**# maximum of two numbers**

**a = 10**

**b = 2**

**number = \[a,b]**

**number.sort()**

**print(number)**

**print(number\[-1])**



**o/p: \[2, 10]**

	**10**



**=================================================================================**



**# prime number in an interval not suitable b/w 1 t0 4**



**num1 = int(input("enter initial number: "))**

**num2 = int(input("enter final number: "))**

**prime\_no = list()   #empty list creation for putting prime number**

**for num in range(num1,num2):**

    **prime = True**

    **for i in range(2,num):**

        **if (num % i) == 0:**

            **prime = False**

    **if num == 1:**

        **prime = False**

    **if prime:**

        **prime\_no.append(num)**

**print("the prime no in an interval is: ",num1,"and",num2,":",prime\_no)**



**o/p:**

**enter initial number: 1**

**enter final number: 11**

**the prime no in an interval is:  1 and 11 : \[2, 3, 5, 7]**

**-------------**

**enter initial number: 1**

**enter final number: 16**

**the prime no in an interval is:  1 and 16 : \[2, 3, 5, 7, 11, 13]**

**=== Code Execution Successful ===**



**=====================================================================================**



**# fibnocci series**



**n = int(input("enter a number of iter: "))**

**if n>2:**

    **f=0**

    **print(f)**

    **s=1**

    **print(s)**

    **count = 2**

    **while count <= n:**

        **t = f+s**

        **print(t)**

        **count = count + 1**

        **f = s**

        **s = t**

**if n == 1:**

    **print(0)**

**if n == 2:**

    **print(0)**

    **print(1)**



**o/p:**

**enter a number of iter: 5**

**0**

**1**

**1**

**2**

**3**

**5**



**=== Code Execution Successful ===**



**================================================================**

**// find sum of array:**



**(i)**

**arr = \[12, 34, 56, 78]**

**print(arr)**

**result = sum(arr)**

**print(result)**



**o/p:**

**\[12, 34, 56, 78]**

**180**



**(ii)**



**ar = \[12, 34, 56, 78]**

**total = 0**

**for i in ar:**

    **total += i**

**print(total)**



**o/p: 180**



**(iii)**



**from functools import reduce**

**arr = \[12,34,56,78]**

**res = reduce(lambda x,y: x + y, arr)**

**print(res)**



**=====================================================================**



**// find max of array:**



**arr = \[12,34,56,78]**

**res = max(arr)**

**print(res)**



**(or)**



**arr = \[12,34,56,78]**

**res = arr\[0]**

**for i in range(1,len(arr)):**

    **if arr\[i] > res:**

        **res = arr\[i]**

**print(res)**



**o/p: 78**



**(or)**



**arr = \[12,34,56,78]**

**arr.sort()**

**res = arr\[-1]**

**print(res)**



**o/p: 78**

    		

**(or)**



**from functools import reduce**

**arr = \[12, 34, 56, 78]**

**res = reduce(max,arr)**

**print(res)**



**=======================================================**



**// sum of elements in list:**



**a = \[10,20,30,40,50]**

**res = sum(a)**

**print(res)**



**(or)  150**

 	**150**



**a = \[10,20,30,40,50]**

**tot = 0**

**for i in a:**

   **tot += i**

**print(tot)**



**==========================================================**



**// multiply all numbers in list:**



**a = \[2,4,8,3]**

**mul = 1**

**for i in a:**

   **mul \*= i**

**print(mul)**



**(or)**



**import math**

**a = \[2,4,8,3]**

**res = math.prod(a)**

**print(res)**



**(or)**



**from functools import reduce**

**from operator import mul**



**a = \[2,4,8,3]**

**res = reduce(mul,a)**

**print(res)**



**o/p : 192**



**============================================**



**// find smallest number in a list:**



**a = \[8,3,5,1,9,12]**



**res = min(a)**

**print(res)**



**(or)**



**a = \[8,3,5,1,9,12]**

**res = a\[0]**

**for val in a:**

   **if val < res:**

      **res = val**

**print(res)**



**(or)**



**a = \[8,3,5,1,9,12]**

**a.sort()**

**res = a\[0]**

**print(res)**



**o/p: 1**



**=====================================================================**



**// find largest number in a list:**



**a = \[8,3,5,1,9,12]**



**res = max(a)**

**print(res)**



**(or)**



**a = \[8,3,5,1,9,12]**

**res = a\[0]**

**for val in a:**

   **if val > res:**

      **res = val**

**print(res)**



**(or)**



**a = \[8,3,5,1,9,12]**

**a.sort()**

**res = a\[-1]**

**print(res)**



**(or)**



**from functools import reduce**

**a = \[8,3,5,1,9,12]**

**reduce(lambda x,y: x if x > y else y,a)**



**o/p: 12**



**==================================================================**



**// second largest element in list:**



**a = \[10,20,4,45,99]**

**max1 = max2 = float('-inf')**

**for num in a:**

    **if num > max1:**

        **max2 = max1**

        **max1 = num**

    **elif num > max2 and num != max1:**

        **max2 = num**

**print(max2)**	



**o/p: 45**



**(or)**



**a = \[10,20,4,45,99]**

**a.sort(reverse=True)**

**res = a\[1]**

**print(res)**



**(or)**



**import heapq**

**a = \[10,20,4,45,99]**

**res = heapq.nlargest(3,a)**

**print(res)**

**print(res\[1])** 

**=====================================================================**



**// even numbers in a list:**



**a = \[1,2,3,4,5,6,7,8,9,10]**

**for i in a:**

    **if i % 2 == 0:**

	**print(i,end = " ")**



**(or)**



**a = \[1,2,3,4,5,6,7,8,9,10]**



**res = \[val for val in a if val % 2 == 0]**

**print(res)**



**(or)**



**a = \[1,2,3,4,5,6,7,8,9,10]**

**res = list(filter(lambda val: val % 2 == 0,a))**

**print(res)**



**o/p:**

**2 4 6 8 10** 

**\[2, 4, 6, 8, 10]**

**\[2, 4, 6, 8, 10]**

**===========================================================================**



**// odd numbers in a list:**



**a = \[1,2,3,4,5,6,7,8,9,10]**

**for i in a:**

    **if i % 2 != 0:**

	**print(i,end = " ")**



**(or)**



**a = \[1,2,3,4,5,6,7,8,9,10]**



**res = \[val for val in a if val % 2 != 0]**

**print(res)**



**(or)**



**a = \[1,2,3,4,5,6,7,8,9,10]**

**res = list(filter(lambda val: val % 2 != 0,a))**

**print(res)**



**o/p:**

**1 3 5 7 9**

**\[1, 3, 5, 7, 9]**

**\[1, 3, 5, 7, 9]**

**====================================================================================**



**// find N largest elements from a list:**



**import heapq**



**l = \[81,52,45,10,3,2,96]**

**res = heapq.nlargest(2,l)**

**print(res)**



**(or)**



**l = \[81,52,45,10,3,2,96]**

**n = 3**

**res = sorted(l,reverse = True)\[:n]**

**print(res)**



**(or)**



**l = \[81,52,45,10,3,2,96]**

**n=2**

**l.sort()**

**print(l\[-n:])**



**o/p:**

**\[96, 81]**

**\[96, 81, 52]**

**\[81, 96]**





**======================================================================**



**// print all even number in a range:**



**starting = 1**

**ending = 10**

**for i in range(starting,ending+1):**

    **if i % 2 == 0:**

        **print(i,end=" ")**



**starting = 1**

**ending = 10**

**res = \[i for i in range(starting,ending+1) if i % 2 == 0]**

**print(res)**



**starting = 1**

**ending = 10**

**for i in range(2,ending+1,2):**

    **print(i,end=" ")** 



**o/p:**

**2 4 6 8 10**

**\[2, 4, 6, 8, 10]**

**2 4 6 8 10** 



**=====================================================================**



**// print all odd number in a range:**



**starting = 1**

**ending = 10**

**for i in range(starting,ending+1):**

    **if i % 2 != 0:**

        **print(i,end=" ")**



**starting = 1**

**ending = 10**

**res = \[i for i in range(starting,ending+1) if i % 2 != 0]**

**print(res)**



**starting = 1**

**ending = 10**

**for i in range(1,ending+1,2):**

    **print(i,end=" ")** 



**o/p:**

**1 3 5 7 9 \[1, 3, 5, 7, 9]**

**1 3 5 7 9** 



**==========================================================================**



**// print positive numbers in a list:**



**a = \[-10,15,0,20,-5,30,-2]**



**for i in a:**

   **if i > 0:**

	**print(i)**





**res = \[val for val in a if val > 0]**

**print(res)**





**res = filter(lambda x: x > 0,a)**

**print(list(res))**



**o/p:**

**15**

**20**

**30**

**\[15, 20, 30]**

**\[15, 20, 30]**



**===========================================================================**

**// print negative numbers in a list:**



**a = \[-10,15,0,20,-5,30,-2]**



**for i in a:**

   **if i < 0:**

	**print(i)**





**res = \[val for val in a if val < 0]**

**print(res)**





**res = filter(lambda x: x < 0,a)**

**print(list(res))**





**o/p:**

**-10**

**-5**

**-2**

**\[-10, -5, -2]**

**\[-10, -5, -2]**



**==================================================================================**



**// find length of a list:**



**a = \[1,2,3,4,5]**

**print(len(a))**



**(or)**



**list\_length = 0**



**for i in a:**

    **list\_length += 1**



**print(list\_length)**



**(or)**



**from operator import length\_hint**

**res = length\_hint(a)**

**print(res)**



**o/p:**

**5**

**5**

**5**

**====================================================================================**



**// reversing a list:**



**a = \[1,2,3,4,5]**

**a.reverse()**

**print(a)**



**o/p:**

**\[5, 4, 3, 2, 1]**



**====================================================================================**



**// clear a list:**



**a = \[1,2,3,4,5]**

**a.clear()**

**print(a)**



**or**



**a = \[1,2,3,4,5]**

**a = \[]**

**print(a)**



**or**



**a = \[1,2,3,4,5]**

**del a\[:]**

**print(a)**



**or**



**while a:**

   **a.pop()**

**print(a)**



**o/p:**

**\[]**

**\[]**

**\[]**

**\[]**

**=====================================================================================**



**// print all positive number in range:**



**a = -5**

**b = 3**



**for i in range(a,b+1):**

    **if i > 0:**

	**print(i,end = " ")**





**while a <= b:**

    **if a > 0:**

	**print(a,end = " ")**

	**a += 1**





**s = -3**

**e = 5**

**res = \[i for i in range(s,e+1) if i > 0]**

**print(res)**



**s = -3**

**e = 5**

**res = filter(lambda x: x > 0, range(s,e+1))**

**print(list(res))**



**o/p:**

**1 2 3** 

**1 2 3** 

**\[1, 2, 3, 4, 5]**

**\[1, 2, 3, 4, 5]**

**=================================================================================**



**//print all negative number in range:**



**a = -5**

**b = 3**



**for i in range(a,b+1):**

    **if i < 0:**

        **print(i,end = " ")**



**(or)**



**s = -3**

**e = 5**

**res = \[i for i in range(s,e+1) if i < 0]**

**print(res)**



**s = -3**

**e = 5**

**res = filter(lambda x: x < 0, range(s,e+1))**

**print(list(res))**



**o/p:**

**-5 -4 -3 -2 -1** 

**\[-3, -2, -1]**

**\[-3, -2, -1]**

**====================================================================================**



**//check for palindrome:**



**s = input("enter a string: ")**

**low = 0**

**high = len(s) - 1 # ex: madam length is 5: 5 -1 = 4**



**while low < high: # 0 < 4, 1 < 3,2<2 - false**

     **if s\[low] != s\[high]: # 0 != 4(true),**

        **print("no")**

        **break**

     **low = low + 1 # increase the low val**

     **high = high - 1 # decrease the high val**

**else:**

        **print("yes")** 



**(or)**



**s = input("enter a string: ")**

**# string s with its reverse s\[::-1]. If they are equal,**

**if s == s\[::-1]:**

    **print("Yes")**

**else:**

    **print("No")**



**o/p:**



**enter a string: malayalam**

**yes**

**enter a string: madam**

**Yes**



**=========================================================================================**

**// reverse words in given string:**



**s = "python is fun"**

**words = s.split()**

**res = " "**



**for word in reversed(words):**

    **res = res + word + " "**

**res = res.strip()**

**print(res)**



**0/p:**



**fun is python**



**(or)**



**str = input("enter a string: ")**

**fin = str.split()\[::-1]**

**print(fin)**

**final = ' '.join(str.split()\[::-1])**

**print(final)**



**o/p:**

**enter a string: python is fun**

**\['fun', 'is', 'python']**

**fun is python**

**==========================================================================================**



**//remove letters from a string:**



**s = "hello world"**

**res = s.replace("l", "")**

**print(res)**



**# filter method**

**s = "hello world"**

**r = ''.join(filter(lambda x: x !="o",s))**

**print(r)**



**# regular expression**

**import re**

**s = "hello world"**

**f = re.sub("\[aeiou]","",s)**

**print(f)**



**o/p:**

**heo word**

**hell wrld**

**hll wrld**

**===========================================================================================**



**// check if string contains substring:**



**s = "Geeks welcome to the Geek kingdom!"**

**if "Geek" in s:**

    **print("substring found")**

**else:**

    **print("substring not found")**



**o/p:substring found**



**if "For" in s:**

    **print("substring found")**

**else:**

    **print("substring not found")**



**o/p: substring not found**



**import operator as op**

**s = "Geeks welcome to the Geek kingdom!"**

**s2 = ("Geek")**

**if op.contains(s,s2):**

    **print("substring found")**

**else:**

    **print("substring not found")**



**o/p: substring found**



**print(s.index("kingdom"))**



**o/p:26**

**================================================================================================**



**// find length of a string:**



**a = "geeks"**

**print(len(a))**



**(or)**



**b = "python"**

**count = 0**

**for char in b:**

   **count = count + 1**

**print(count)**



**o/p:**

**5**

**6**

**================================================================================================**

**// add two matrices:**



**a = \[\[1,2,3],\[4,5,6],\[7,8,9]]**

**b = \[\[9,8,7],\[6,5,4],\[3,2,1]]**

**res = \[\[0,0,0],\[0,0,0],\[0,0,0]]**

**for i in range(len(a)):**

    **for j in range(len(a\[0])):**

        **res\[i]\[j] = a\[i]\[j] + b\[i]\[j]**

        **# print addition result in vertical single line 10 10 10....**

        **print(res\[i]\[j])**



**for r in res:**

    **print(r)**   



**o/p:**

**\[10, 10, 10]**

**\[10, 10, 10]**

**\[10, 10, 10]**



**(or)**



**import numpy as np**

**a = \[\[1,2,3],\[4,5,6],\[7,8,9]]**

**b = \[\[9,8,7],\[6,5,4],\[3,2,1]]**

**res = a+b**

**print(res)**



**(or)**



**a = \[\[1,2,3],\[4,5,6],\[7,8,9]]**

**b = \[\[9,8,7],\[6,5,4],\[3,2,1]]**

**res = \[\[a\[i]\[j] + b\[i]\[j] for j in range(len(a\[0]))] for i in range(len(a))]**

**for r in res:**

    **print(r)**

**===================================================================================================**



**// multiply two matrices:**



**import numpy as np**

**A = \[\[12,7,3],**

     **\[4,5,6],**

     **\[7,8,9]]**



**B = \[\[5,8,1,2],**

     **\[6,7,3,0],**

     **\[4,5,9,1]]**



**res = np.dot(A,B)**

**print(res)**



**for row in res:**

   **print(row)**



**o/p:**

**\[\[114 160  60  27]**

 **\[ 74  97  73  14]**

 **\[119 157 112  23]]**



**(or)**



**x = \[\[1, 2],\[3, 4]]**

**y = \[\[1, 2],\[3, 4]]**



**result = \[\[0,0],\[0,0]]**

**for i in range(len(x)):**

    **for j in range(len(y\[0])):**

        **for k in range(len(y)):**

            **result\[i]\[j] = result\[i]\[j] + x\[i]\[k] \* y\[k]\[j]**

            **print(result\[i]\[j])   //for this vertical print ele**

**for row in result:**

    **print(row)**



**o/p:**

**\[7, 10]**

**\[15, 22]**

**=============================================================================**

**// find size of the tuple in python:**



**tup = (0,1,2,'a',3)**

**print(tup)**

**print(len(tup))**



**o/p: 5**



**import sys**

**tup = (0,1,2,'a',3)**

**print(sys.getsizeof(tup))**



**o/p:80**

**============================================================================**

**// maximum and minimum k ekements in tuple:**



**import heapq**

**tup = (0,1,2,5,3)**

**k = 2**

**s\_ele = heapq.nsmallest(k,tup)**

**l\_ele = heapq.nlargest(k,tup)**

**print(s\_ele)**

**print(l\_ele)**



**o/p:**

**\[0, 1]**

**\[5, 3]**



**tup = (0,1,2,5,3)**

**k = 2**

**res\_sor = sorted(tup)**

**print(res\_sor)**

**mi = res\_sor\[:k]**

**ma = res\_sor\[-k:]**

**print(mi)**

**print(ma)**



**o/p:\[0, 1, 2, 3, 5]**

**\[0, 1]**

**\[3, 5]**

**===============================================================================**

**// add tuple to list and viceversa:**



**a = \[1,2,3]**

**b = (4,5)**

**c = \[6,7]**

**# add tuple to list a**

**a.extend(b)**

**print(a)**



**o/p:\[1, 2, 3, 4, 5]**



**# by convert c\_list to tuple datatype and add\_c to b\_tuple**

**d = b + tuple(c)**

**print(d)**



**o/p:(4, 5, 6, 7)**

**===============================================================================**

**// removes tuples of length k:**



**t1 = \[(4,5),(4,),(8,6,7),(1,),(3,4,6,7)]**

**k = 1**

**res = \[]**

**for t in t1:**

   **if len(t) != k:**

      **res.append(t)**

**print(res)**

	

**o/p: \[(4, 5), (8, 6, 7), (3, 4, 6, 7)]**

**==============================================================================**

