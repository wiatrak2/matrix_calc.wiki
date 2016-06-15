## equation_matrix (template)
```C++
template <typename T>
class equation_matrix : public square_matrix <T>
```
obiekty klasy `equation_matrix` reprezentują macierze równań. Można dzięki nim wyliczyć wartości niewiadomych w równaniu. Macierze takie muszą mieć niezerowy wyznacznik oraz rozmiar n x n, stąd dziedziczenie po `square_matrix`.

### konstruktory
```C++
    equation_matrix ( std::initializer_list < std::initializer_list <T> > init )
    : square_matrix<T>::square_matrix (init)
    {
        if (square_matrix<T>::determinant ( ) == 0)
            throw std::runtime_error("equation matrix fault, matrix dimension = 0");
    }
...
```
konstruktory klasy `equation_matrix` wywołują konstruktory klasy `square_matrix` sprawdzając, czy wyznacznik jest niezerowy.
### metody
```C==
private:
    T swap_det ( int c, vector <T> vec )
public:
    vector<T> equation ( vector <T> results )
```
metoda `equation` przyjmuje jako parametr obiekt klasy `vector` będący prawą stroną układu równań. Za pomocą Wzorów Cramera oblicza wartości niewiadomych korzystając z metody `swap_det`.