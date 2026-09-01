# python-practice-
programs and exercises while learning python..

#simple calculator
 

Num_1 = float(input("Enter 1st num : "))
operator = input("Enter an operator ( + - * /): ")
Num_2 = float(input("Enter 2nd num : "))

if operator == "+" :
  result  = Num_1 + Num_2
  print (result)
  
elif operator == "-" :
  result = Num_1 - Num_2
  print(result)
  
elif operator  == "*" :
  result = Num_1 * Num_2
  print(result)
  
elif operator == "/" :
  result = Num_1 /Num_2
  print(result)
  
else :
  print(error)
  
