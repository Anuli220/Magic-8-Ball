import random
import time

answers = ["Yes", "No", "Definitely", "No chance!", "Ask again later", "Maybe"]

print("Ask any yes or no question for an answer! type [QUIT] to exit")

questionCount = 0

while True:
  question = input("What is your question?")
  check = question.lower()
  
  if question == "QUIT":
    print("Thanks for playing!")
    break
  
  if question.strip() == "":
    print("please ask a real question")
    continue
  
  questionCount += 1
  
  print("Shaking the Magic 8 Ball...")
  time.sleep(2)
  
  reply = random.choice(answers)
  print(reply)
  
