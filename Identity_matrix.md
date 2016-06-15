## identity_matrix (template)
```C++
template <typename T>
class identity_matrix : public square_matrix <T>
```
obiekty klasy `identity_matrix` reprezentują macierz jednostkową. Jako, że macierz ta musi być macierzą kwadratową, klasa `identity_matrix` dziedziczy po `square_matrix`

### konstruktory
```C++
    identity_matrix (int size)
```
konstruktor przyjmujący jako parametr `int size` towrzy macierz jednostkową rozmiarów size x size.