# Objektinio programavimo egzaminas

## Praktinės užduotys

1. Patobulinkite [5-ojo pratybų darbo](https://github.com/objprog/paskaitos2019/wiki/5-oji-užduotis), **1-osios užduoties** realizaciją taip, kad output'e (išoriniame faile) pirma išvestų išrūšiuotus (abėcėlės tvarka) visus žodžius, kurie tekste pasikartojo 2 kartus, po to išrūšiuotus visus, kurie tekste pasikartojo 3 kartus ir t.t.
2. Patobulinkite 5-ojo pratybų darbo, **2-osios užduoties** realizaciją taip, kad jeigu tas pats žodis kelis kartus buvo panaudotas **toje pačioje eilutėje**, tai *cross-reference* lentelėje turi būti nurodytas **tik vieną kartą**.
3. Dar labiau patobulinkite 5-ojo pratybų darbo, **2-osios užduoties** realizaciją taip, kad output'as būtų sudarytas ne iš vieno (galima labai ilgo stulpelio), bet iš dviejų daugiau-mažiau lygių "stulpelių".

## Testas

### 1 klausimas

```cpp
#include <iostream>
class Vector {
  int sz;
  double* elem;
 public:
  Vector(int s) {
    sz = s;
    elem = new double[s];
  }
  int size() const { return sz; }
  double& operator[](int i) { return elem[i]; }
};

void printElements(const Vector& v) {
    for (int i = 0; i < v.size(); ++i) {
        std::cout << v[i] << " ";
    }
}

int main() {
  Vector v(10);
  printElements(v);
  // Ką gausime paleidę (compile+link+run) programą?
}
```

Teisingą atsakymą pažymėti:
- [ ] 0 0 0 0 0 0 0 0 0 0
- [ ] Dešimt *undefined* reikšmių ("šiukšlių")
- [ ] Klaidą. **Paaiškinkite kodėl (ištaisykite ją)**:
- [ ] Kitas atsakymas. **Įrašykite čia**: 

### 2 klausimas

```cpp
#include <iostream>
class Vector {
  int sz;
  double* elem;
 public:
  Vector(int s) {
    sz = s;
    elem = new double[s]();
  }
  int size() const { return sz; }
  double& operator[](int i) { return elem[i]; }
};

int main() {
  Vector *v = new Vector[10];
  std::cout << (*v)[0] << std::endl;
  // Ką gausime paleidę (compile+link+run) programą?
}
```

Teisingą atsakymą pažymėti:
- [ ] 0
- [ ] *Undefined* reikšmę ("šiukšlę")
- [ ] Klaidą. **Paaiškinkite kodėl (ištaisykite ją)**:
- [ ] Kitas atsakymas. **Įrašykite čia**: 

### 3 klausimas

```cpp
#include <iostream>
int function() {
    int i = 1;
    return i;
}

int main() {
  int& val = function();  
  std::cout << val << std::endl;
  // Ką gausime paleidę (compile+link+run) programą?
}
```

Teisingą atsakymą pažymėti:
- [ ] 1
- [ ] *Undefined* reikšmę ("šiukšlę")
- [ ] Klaidą. **Paaiškinkite kodėl (ištaisykite ją)**:
- [ ] Kitas atsakymas. **Įrašykite čia**: 

### 4 klausimas

```cpp
#include <iostream>

class Base {
 public:
    virtual std::string whoAmI() { return "Base"; }
};

class Derived: public Base {
 public:
    std::string whoAmI() const { return "Derived"; } 
};

int main() {
    Derived d;
    Base &refB = d;
    std::cout << refB.whoAmI();
    // Ką gausime paleidę (compile+link+run) programą?
}
```

Teisingą atsakymą pažymėti:
- [ ] Base. **Paaiškinkite kodėl:**
- [ ] Derived. **Paaiškinkite kodėl:**
- [ ] Klaidą. **Paaiškinkite kodėl (ištaisykite ją)**:
- [ ] Kitas atsakymas. **Įrašykite čia**: 

### 5 klausimas

```cpp
// 1-a Base klasės realizacija
class Base {
protected:
    std::string vardas;
    Base(std::string v = "") : vardas{v} { }
public:
    virtual std::string whoAmI() { return "Base"; }
};

// 2-a Base klasės realizacija
class Base final {
protected:
    std::string vardas;
public:
    Base(std::string v = "") : vardas{v} { }
    virtual std::string whoAmI() { return "Base"; }
};

// 3-a Base klasės realizacija
class Base {
protected:
    std::string vardas;
public:
    Base(std::string v = "") : vardas{v} { }
    virtual std::string whoAmI() = 0;
};
```

Apibūdinkite kiekvienos iš šių trijų Base klasės realizacijų specifiką - ką galime ir negalime daryti su tokiomis klasėmis/jų objektais?
