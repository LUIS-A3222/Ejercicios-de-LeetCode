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
  
### -69 Sqrt(x)

    class Solution {
    public int mySqrt(int x) {

        long cuadrado = 0;
        int i = 0;

        while (cuadrado <= x) {
            cuadrado =  i * i;
            i++;
        }

        return i - 2;
        }
    }

<img width="1876" height="1080" alt="image" src="https://github.com/user-attachments/assets/badfde11-2af9-44dd-a59b-7f329a5427b7" />

### -70 

    class Solution {
    public int climbStairs(int n) {

        int anterior = 1;
        int actual = 2;
        int salida = 0;
        if (n == 1) return 1;
        if (n == 2) return 2;

        for (int i = 3; i <= n; i++) {

            salida = anterior + actual;

            anterior = actual;
            actual = salida;
        }

        return actual;
      }
    }
  
<img width="1876" height="1080" alt="image" src="https://github.com/user-attachments/assets/f605659c-42d2-42b3-b76c-e4f4d602c50f" />

### -83 Remove Duplicates from Sorted List

    class Solution {
    public ListNode deleteDuplicates(ListNode head) {
      
      ListNode actual = head;
      

        while (actual != null && actual.next != null){
            if(actual.val == actual.next.val){

                actual.next = actual.next.next;
                
            }else{
                actual = actual.next;
                }
            }
            return head;
        }
    }

<img width="1876" height="1080" alt="image" src="https://github.com/user-attachments/assets/3d541793-57b3-43dd-9246-fb99a797f200" />

### 88. Fusionar matriz ordenada

    class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {

        int i = m - 1;
        int j = n - 1;
        int k = m + n - 1;

        while(j != -1){

            if(i >= 0 && nums1[i] > nums2[j]){
                nums1[k] = nums1[i];
                i--;
            }else{
                nums1[k] = nums2[j];
                j--;
            }

            k--;
        }
      }
    }

 <img width="1876" height="1080" alt="image" src="https://github.com/user-attachments/assets/65d6d029-7a1e-430d-8870-17f1d4ffaf67" />
 
### 112. Path Sum (Investigar sobre la estructura Heap) 

### 119. Pascal's Triangle II 

### 125. Valid Palindrome 

    class Solution {

    public boolean isPalindrome(String s) {

        int min = 0;
        int max = s.length() - 1;

        char left;
        char right;

        while (min < max) {

            for (; min < max && !esSignificativo(s.charAt(min)); min++) {
            }

            for (; min < max && !esSignificativo(s.charAt(max)); max--) {
            }

            left = normalizar(s.charAt(min));
            right = normalizar(s.charAt(max));

            if (left != right) {
                return false;
            }

            min++;
            max--;
        }

        return true;
    }

    public boolean esSignificativo(char c) {
        return Character.isLetterOrDigit(c);
    }

    public char normalizar(char c) {
        return Character.toLowerCase(c);
      }
    }

<img width="1877" height="1068" alt="image" src="https://github.com/user-attachments/assets/51c3f872-6884-401a-9c99-f48c7d82804b" />
### 148. Ordenar lista

     class Solution {

    public int contarNodos(ListNode head) {
    int contador = 0;
    ListNode actual = head;
    while (actual != null) {
        contador++;
        actual = actual.next;
    }
    return contador;
    }

     public ListNode sortList(ListNode head) {

        int cantidad = contarNodos(head);

        for (int i = 0; i < cantidad - 1; i++) {
            boolean intercambio = false;
            ListNode actual = head;
              while (actual != null && actual.next != null) { 
                if (actual.val > actual.next.val) {

                    int valPrincipal = actual.val;
                    actual.val = actual.next.val;
                    actual.next.val = valPrincipal;
                    intercambio = true;
                }
                actual = actual.next;
            }
            if (!intercambio) {
                break;
            }
        }

        return head;
      }
    }

  <img width="1877" height="1068" alt="image" src="https://github.com/user-attachments/assets/45e3edb8-05bb-4484-badd-8bd50f55ce06" />

### -141 Ciclo de lista enlazada


        public class Solution {
        public boolean hasCycle(ListNode head) {

        ListNode lento = head;
        ListNode rapido = head;

        while (rapido != null && rapido.next != null) {

            lento = lento.next;
            rapido = rapido.next.next;

            if (lento == rapido) {
                return true;
            }
        }
        return false;
      }
    }
<img width="1871" height="1037" alt="image" src="https://github.com/user-attachments/assets/24f4036b-9dec-496b-8f77-5c091095aa11" />

### 168. Título de la columna de una hoja de Excel

    class Solution {
    public String convertToTitle(int c) {

        StringBuilder columna = new StringBuilder();
        String abecedario = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
        while (c != 0) {
            c--;
            int residuo = c % 26;
            char letra = abecedario.charAt(residuo);
            columna.append(letra);
            c = c / 26;
        }
        columna.reverse();
        return columna.toString();
     }
    }

<img width="1871" height="1037" alt="image" src="https://github.com/user-attachments/assets/7255c46a-a52d-4254-97c4-2bf42f21a53c" />

### 169. Majority Element
    class Solution {
    public int majorityElement(int[] nums) {

        
        int vecesAnteriores = 0;
        int numeroMayor = 0;

        for(int i = 0; i <= nums.length -1; i++){
            int x = nums[i];
            int vecesActuales = 1;
            for(int j = i + 1; j <= nums.length -1; j++){
                int y = nums[j];
              
               if(x == y){
                vecesActuales++;
               }
                
            }
            if(vecesActuales > vecesAnteriores){
                vecesAnteriores = vecesActuales;
                 numeroMayor = x;
                }
            }  
            return numeroMayor; 
        }
    }

<img width="1920" height="1071" alt="image" src="https://github.com/user-attachments/assets/c69c8695-207e-442a-87dc-6d44b97a5b74" />

### 171. Excel Sheet Column Number
    class Solution {
    public int titleToNumber(String columnTitle) {
       int resultado = 0;
      int val;

        for(int i = 0; i < columnTitle.length(); i++){

           val = columnTitle.charAt(i) - 'A' + 1;
            resultado = resultado * 26 + val;
        }
        return resultado;
      }
  }
<img width="1920" height="1071" alt="image" src="https://github.com/user-attachments/assets/9e7ed19c-4202-487b-a9b5-4b0b481110cc" />

### 190. Reverse Bits
### 191. Number of 1 Bits
### 203. Remove Linked List Elements
### 205. Isomorphic Strings
### 206. Reverse Linked List
### 217. Contains Duplicate

    class Solution {
    public boolean containsDuplicate(int[] nums) {

        for(int i = 0; i <= nums.length-1; i ++){

            int  x = nums[i];

            for(int j = i + 1; j <= nums.length -1; j++){

               int y = nums[j];

                if(x == y) {                    
                    return true;                    
                }
            }

        }
         return false;
    }
    }

<img width="1920" height="1071" alt="image" src="https://github.com/user-attachments/assets/e5f4bfa6-c5a9-4962-bfe0-b0b3bd0894bb" />

### 219. Contains Duplicate II
### 228. Summary Ranges



  







