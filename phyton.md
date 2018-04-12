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
                return self.buscar(dato, a.right)![](https://github.com/antonioalbertoace/Arboles/commit/5a7762ffc5caad4dc4f4eee9392546ea71533bbe)