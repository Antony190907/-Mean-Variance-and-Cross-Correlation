# -Mean-Variance-and-Cross-CorrelationEXPT.NO.5	SIMULATION OF MEAN AND VARIANCE USING SCILAB
# AIM:
To write a program for mean, variance and cross correlation in SCILAB and verify the output.

# EQUIPMENTS Needed

●	Computer with i3 Processor

●	SCI LAB


# Algorithm
1.	Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function.
2.	Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range.
3.	Evaluate the Function: Compute the function values at each of these sample points.
4.	Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values.
5.	Display Results: Output the computed mean variance and Cross Correlation PROCEDURE
●	Refer Algorithms and write code for the experiment.
●	Open SCILAB in System
●	Type your code in New Editor
●	Save the file
●	Execute the code
●	If any Error, correct it in code and execute again
●	Verify the generated results


# PROGRAM:
```
clear;
clc; 
clear;
function X=f(x);
z=4*(1-x)^3;
X=x*z;
endfunction;
a=0;
b=1;

EX=intg(a,b,f);//Mean value of X 
function Y=c(y);
z=4*(1-y)^3;//Marginal Probability Density Function 
Y=y*z;
endfunction;
EY=intg(a,b,c);//Mean value of Y 
disp("i)Mean of X =",EX); 
disp(" Mean of Y =",EY);



//Variance
function X=g(x);
z=4*(1-x)^3;//Marginal Probability Density Function 
X=x^2*z;
endfunction; 
a=0;
b=1;
EX2=intg(a,b,g); 
function Y=h(y);
z=4*(1-y)^3;//Marginal Probability Density Function 
Y=y^2*z;
endfunction;
EY2=intg(a,b,h);
vX2=EX2-(EX)^2;//Variance of X 
vY2=EY2-(EY)^2;//Variance of Y 
disp("ii)Variance of X",vX2); 
disp(" Variance of Y",vY2);
//Cross Correlation

x= input("type in the reference sequence="); 
y= input("type in the second sequence="); 
n1=max(size(y))-1;
n2=max(size(x))-1;
r=corr(x,y,n1);
plot2d3('gnn',r);
```


# OUTPUT

 
<img width="408" height="313" alt="output mean,var" src="https://github.com/user-attachments/assets/d587350d-b757-4886-849a-241b66dcfdcf" />
<img width="1365" height="767" alt="output cross-corr" src="https://github.com/user-attachments/assets/0a8f7dae-f836-4245-9745-0756a0bc2977" />









# RESULT:
Thus the mean , variance and cross correlation are executed in Scilab and output is verified. 
