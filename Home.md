package arbol;

public class Arbol { private NodoArbol raiz;

public Arbol() { raiz = null; }

public void insertarNodo( int valorInsertar ) { if ( raiz == null ) raiz = new NodoArbol( valorInsertar ); else raiz.insertar( valorInsertar ); } public void recorridoPreorden() { ayudantePreorden( raiz ); } // fin del método recorridoPreorden // método recursivo para realizar el recorrido preorden private void ayudantePreorden( NodoArbol nodo ) { if ( nodo == null ) return; System.out.printf( "%d ", nodo.datos ); ayudantePreorden( nodo.nodoIzq ); ayudantePreorden( nodo.nodoDer ); }

public void recorridoInorden() { ayudanteInorden( raiz ); } private void ayudanteInorden( NodoArbol nodo ) { if ( nodo == null ) return; ayudanteInorden( nodo.nodoIzq ); System.out.printf( "%d ", nodo.datos ); ayudanteInorden( nodo.nodoDer ); }

public void recorridoPostorden() { ayudantePostorden( raiz ); } private void ayudantePostorden( NodoArbol nodo ) { if ( nodo == null ) return; ayudantePostorden( nodo.nodoIzq ); ayudantePostorden( nodo.nodoDer ); System.out.printf( "%d ", nodo.datos ); } }

class NodoArbol {

NodoArbol nodoIzq; int datos; NodoArbol nodoDer;

public NodoArbol( int datosNodo ) { datos = datosNodo; nodoIzq = nodoDer = null; }

public void insertar( int valorInsertar ){

if ( valorInsertar < datos ) { if ( nodoIzq == null ){

nodoIzq = new NodoArbol( valorInsertar ); nodoIzq.insertar( valorInsertar ); } else if ( valorInsertar > datos ) { // inserta nuevo NodoArbol if ( nodoDer == null ) nodoDer = new NodoArbol( valorInsertar ); else nodoDer.insertar( valorInsertar ); } } } }

import java.util.Random;

public class PruebaArbol { public static void main( String args[] ) { Arbol arbol = new Arbol(); int valor; Random numeroAleatorio = new Random();

System.out.println( "Insertando los siguientes valores: " );

// inserta 10 enteros aleatorios de 0 a 99 en arbol for ( int i = 1; i <= 9; i++ ) { valor = numeroAleatorio.nextInt( 100 ); System.out.print( valor + " " ); arbol.insertarNodo( valor ); } // fin de for

System.out.println ( "\n\nRecorrido preorden" ); arbol.recorridoPreorden(); // realiza recorrido preorden de arbol

System.out.println ( "\n\nRecorrido inorden" ); arbol.recorridoInorden(); // realiza recorrido inorden de arbol

System.out.println ( "\n\nRecorrido postorden" ); arbol.recorridoPostorden(); // realiza recorrido postorden de arbol System.out.println(); } // fin de main } // fin de la clase PruebaArbol

![](https://github.com/antonioalbertoace/Arboles/blob/master/arbol%20java.PNG)


phyton

import os

class node(): def init(self, dato): self.left = None self.right = None self.dato = dato

class arbol(): def init(self): self.root = None

def insert(self, a, dato):
    if a == None:
        a = node(dato)
    else:
        d = a.dato
        if dato < d:
            a.left = self.insert(a.left, dato)
        else:
            a.right = self.insert(a.right, dato)
    return a

def inorder(self, a):
    if a == None:
        return None
    else:
        self.inorder(a.left)
        print(a.dato)
        self.inorder(a.right)

def preorder(self, a):
    if a == None:
        return None
    else:
        print(a.dato)
        self.preorder(a.left)
        self.preorder(a.right)

def postorder(self, a):
    if a == None:
        return None
    else:
        self.postorder(a.left)
        self.postorder(a.right)
        print(a.dato)

def buscar(self, dato, a):
    if a == None:
        return None
    else:
        if dato == a.dato:
            return a.dato
        else:
            if dato < a.dato:
                return self.buscar(dato, a.left)
            else:
                return self.buscar(dato, a.right)
tree = arbol()

while True: os.system("cls") print("Arbol ABB") opc = input("\n1.-Insertar nodo \n2.-Inorden \n3.-Preorden \n4.-Postorden \n5.-Buscar \n6.-Salir \n\nElige una opcion -> ")

if opc == '1':
    nodo = input("\nIngresa el nodo -> ")
    if nodo.isdigit():
        nodo = int(nodo)
        tree.root = tree.insert(tree.root, nodo)
    else:
        print("\nIngresa solo digitos...")
elif opc == '2':
    if tree.root == None:
        print("Vacio")
    else:
        tree.inorder(tree.root)
elif opc == '3':
    if tree.root == None:
        print("Vacio")
    else:
        tree.preorder(tree.root)
elif opc == '4':
    if tree.root == None:
        print("Vacio")
    else:
        tree.postorder(tree.root)
elif opc == '5':
    nodo = input("\nIngresa el nodo a buscar -> ")
    if nodo.isdigit():
        nodo = int(nodo)
        if tree.buscar(nodo, tree.root) == None:
            print("\nNodo no encontrado...")
        else:
            print("\nNodo encontrado -> ",tree.buscar(nodo, tree.root), " si existe...")
    else:
        print("\nIngresa solo digitos...")        
elif opc == '6':
    print("\nElegiste salir...\n")
    os.system("pause")
    break
else:
    print("\nElige una opcion correcta...")
print()
os.system("pause")
print()
![](https://github.com/antonioalbertoace/Arboles/blob/master/Captura.PNG)
![](https://github.com/antonioalbertoace/Arboles/blob/master/2.PNG)