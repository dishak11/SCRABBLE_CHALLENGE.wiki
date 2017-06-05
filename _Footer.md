### **ABOUT OUR ALGORITHM**
We have used a basic algorithm.
1. We have taken input and then sorted it alphabetically so that we can overcome extra looping of unnecessary words.
2. Then we have converted the string into upper case letters so that we can compare words in sowpods.txt easily.
3. We have also added a command to handle the case in which sowpods.txt file is missing.
4. Then from the sowpods.txt file, we have taken each word and compared it with the word in the rack.
   * if any letter matches any letter in the rack, then that letter is deleted from rack to ease the issue of multiple occurrences of a letter in the word.
   * if the word is created by letters from the rack then its score is calculated and updated in the dictionary named answer.
5. We now display the list of all possible words made by rack by sorting it by scores.
