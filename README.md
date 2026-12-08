# Ejercicios-de-LeetCode
Problemas de LeetCode ICC
- 9. Palindrome Number
  
         class Solution {
 
          public boolean isPalindrome(int x) {
  
            int original = x;
            int reverso = 0;
              if (x < 0 || x % 10 == 0) {
                return false;
                }
            for (; x != 0; ) {
                int digito = x % 10;
                reverso = reverso * 10 + digito;
                x = x / 10;      }
            return original == reverso;
          }
         }

<img width="1857" height="1076" alt="image" src="https://github.com/user-attachments/assets/b0756dd8-f251-41ae-9fc9-5731e0042ff8" />
- 13. Roman to Integer
      
          class Solution {

            public int valorRomano(char c){
            if(c == 'I'){return 1;}
            else if(c == 'V'){return 5;}
            else if(c == 'X'){return 10;}
            else if(c == 'L'){return 50;}
            else if(c == 'C'){return 100;}
            else if(c == 'D'){return 500;}
            else if(c == 'M'){return 1000;}

              return 0;
            }

                    public int romanToInt(String s) {        
                      int entero = 0;
                      for(int i = 0; i < s.length(); i++){
                          int actual = valorRomano(s.charAt(i));
                          if(i < s.length() - 1){
                              int siguiente = valorRomano(s.charAt(i + 1));
                          if(actual < siguiente){   entero -= actual;     }else{  entero += actual;  }     }else{  entero += actual;   }
          }
            return entero;
            }
          }
<img width="1857" height="1076" alt="image" src="https://github.com/user-attachments/assets/bc2851b1-5b58-419e-b045-010ca962a1bb" />

- 14 Longest Common Prefix
  
      class Solution {

      public String longestCommonPrefix(String[] strs) {
        StringBuilder prefijo = new StringBuilder();
          for (int i = 0; i < strs[0].length(); i++) {
            boolean coincidencia = true;
         for (int j = 1; j < strs.length; j++) {
           if (i < strs[j].length() && strs[j].charAt(i) == strs[0].charAt(i)) {               
            }else{
                coincidencia = false;
                break;
            }
        }
        if (!coincidencia) {
        break;
        }
         prefijo.append(strs[0].charAt(i));
        }
      return prefijo.toString();
       }
      }
<img width="1857" height="1076" alt="image" src="https://github.com/user-attachments/assets/bd744d63-b1a6-460b-b2e9-60fe66a1eefe" />

20. Valid Parentheses

        class Solution {

        public boolean isValid(String s) {
          Stack<Character> pila = new Stack<>();        
          for(int i = 0; i < s.length(); i++){
            char actual = s.charAt(i);
             if (actual == '(' || actual == '{' || actual == '[') {
                pila.push(actual);
                }

            if (actual == ')' || actual == '}' || actual == ']') {
                  if (pila.isEmpty()) {
                    return false;
                    }

                char ultimo = pila.peek();
             if ((ultimo == '(' && actual == ')') || (ultimo == '{' && actual == '}') || (ultimo == '[' && actual == ']')) {
                pila.pop();  } else {  return false;         }
                }                
        }
        return pila.isEmpty();
          }
        }

<img width="1857" height="1076" alt="image" src="https://github.com/user-attachments/assets/645ab400-4777-460d-9d7b-37697f059fbd" />
21. Merge Two Sorted Lists 

    class Solution {

    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(-1);
        ListNode tail = dummy;
        ListNode actual1 = list1;
        ListNode actual2 = list2;

        while (actual1 != null && actual2 != null) {
            if (actual1.val <= actual2.val) {
                tail.next = actual1;
                tail = actual1;
                actual1 = actual1.next;
            } else {
                tail.next = actual2;
                tail = actual2;
                actual2 = actual2.next;
            }
        }

        tail.next = (actual1 != null) ? actual1 : actual2;
        return dummy.next;
    }
    }
    
<img width="1857" height="1076" alt="image" src="https://github.com/user-attachments/assets/6c45a023-07c9-4408-82ea-99448ccc2f1a" />

- 67 Add Binary
  
      class Solution {
          public String addBinary(String a, String b) {      
         StringBuilder respuesta = new StringBuilder();      
          int acarreo = 0;
          int A = 0;
          int B = 0;
          int Suma = 0;
          int i = a.length() - 1;
          int j = b.length() - 1;
        
           while (i >= 0 || j >= 0 || acarreo > 0) {        
            A = (i >= 0 && a.charAt(i) == '1') ? 1 : 0;
            B = (j >= 0 && b.charAt(j) == '1') ? 1 : 0;        
            Suma = A + B + acarreo;        
            int digito = Suma % 2;
            acarreo = Suma / 2;        
            respuesta.append(digito);
            i--;
            j--;
        }
        respuesta.reverse();
        return respuesta.toString();
                }
        }
  <img width="1857" height="1076" alt="image" src="https://github.com/user-attachments/assets/62446c62-8210-4ca0-90cf-fec15b987b5c" />






