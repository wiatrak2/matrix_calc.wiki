## square_matrix (template)
```C++
template <typename T>
class square_matrix : public matrix <T>
```
klasa sqare_matrix dziedziczy po klasie matrix. Jej obiekty reprezentują macierz kwadratową.

### konstruktory
```C++
    square_matrix (std::initializer_list < std::initializer_list <T> > init)
    : matrix<T>::matrix (init)
    {
        if (matrix<T>::column != matrix<T>::row)
            throw std::runtime_error("not a sqare matrix");
    }
    
    square_matrix ( )
    : matrix<T>::matrix ( )
    { }
    
    square_matrix ( const std::vector< std::vector<T> > & init )
    : matrix<T>::matrix (init)
    {
        if (matrix<T>::column != matrix<T>::row)
            throw std::runtime_error("not a sqare matrix");
    }
    
    square_matrix ( const std::vector< vector <T> > & init )
    : matrix<T>:: matrix (init)
    {
        if (matrix<T>::column != matrix<T>::row)
            throw std::runtime_error("not a sqare matrix");
    }
    
    square_matrix ( const matrix <T> & m )
    : matrix<T>::matrix (m)
    {
        if (matrix<T>::column != matrix<T>::row)
            throw std::runtime_error("not a sqare matrix");
    }
```
konstruktory klasy `square_matrix` wywołują konstruktory nad klasy sprawdzając jednocześnie, czy macierz jest prawidłowych rozmiarów.

### dodatkowe metody
```C++
    T determinant ( )
```
metoda `determinant` oblicza wyznacznik macierzy za pomocą Eliminacji Gaussa.