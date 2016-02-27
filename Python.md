Python est un langage script et interactif. Comme dans matlab, vous pouvez exécuter des fonctions, faire des calculs et utiliser des affichages graphiques, par le biais de scripts ou directement dans la console. Python est un langage faiblement typé. Le symbole # sert pour les commentaires.

##Opérations de bases 

les nombres : comme une calculette
```
1+1
2*2.5
3/2. #réel
3/2 #entier
3**4 #puissance
```

les booléens :
```
3<2
2<3 and 2<5
(not (3==5 or 2>4))
```

variables :
```
a=1;b=2<4;
print a,b
type(a)
type(b)
```

les listes :
```
a=[0,1,2,3];b=[4,5,6] 
a
c=a+b
c[0]
c[1:]
c[1:3]
c[-1]    #dernier élément du tableau
c[-3:-1]
len(c)
```

les dictionnaires :
```
d={"a":2, "b":3, "c":4}
d["a"]
d["d"]="e"
d
```

Fonctions :
une fonction peut être soit appliquée à une variable (comme dans len(a)) soit dépendre de la variable et être appliquée à partir de la variable :
```
a= [1,2,3,4,2,2]
a.count(2)
a.pop()
```