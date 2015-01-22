# Board creation and removing
> Id: 1  
> Owner: Niko Lehtovirta  
> Date: 22.01.2014  
> Comments: Test completed succesfully
  
### Needed testing tools 
- Operating system: Windows 7 professional, service pack 1
- Browser: Mozilla Firefox 35.0     
- Contriboard empty (no created boards)    
  
### Test case steps
1. Log in  
2. Create 5 boards (text doesn't matter)  
3. Log out  
4. Log in  
5. Remove 2 first created boards  
6. Log out again  
7. Log in  
8. Remove 2 last created boards  
9. Log out  
10. Log in  
  
### End state  
- If contriboard has 3rd created borad intact then PASS  
- If something else happens then FAIL   

