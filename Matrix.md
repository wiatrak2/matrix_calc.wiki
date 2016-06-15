## matrix (template)
```C++
template <typename T>
class matrix
```

klasa `matrix` to reprezentacja macierzy dowolnego typu o wymiarach n x m. 

### pola
```C++
protected:
    int swap_counter;
public:
    size_t row;
    size_t column;    
    std::vector < std::vector <T> > mtx;
```

pole `swap_counter` oblicza ilość zamian wierszy przy Eliminacji Gaussa co jest potrzebne do ustalenia znaku wyznacznika macierzy. `row` i `column` wyznaczają rozmiar macierzy, a `mtx` to reprezentacja danej macierzy.

### konstruktory
```C++
    matrix ( )
    matrix (std::initializer_list < std::initializer_list <T> > init)
    matrix ( const std::vector< std::vector<T> > & init )
    matrix ( const std::vector< vector <T> > & init )
    matrix ( const matrix <T> & m ) 

```

konstruktor pusty ustawia wymiary macierzy na 0 a `mtx` na wektor pusty. Dostępny jest copy constructor a także konstruktory używające `std::vector` `std::initializer_list` (opisanej w Vector) oraz fuzji `std::vector` z obiektem klasy `vector`

### metody
```C++
    void pivot ( int i, int row_begin )
    void gaussEliminaton ( )
    int rank ( )
    int eq_res_amount ( vector <T> results )
    void transpose ( )
    vector <T> rowToVector (int i) const
    vector <T> columnToVector ( int i ) const
    template <typename T>
    matrix <T> vecToMtx (const vector <T> & v)
```

metoda `gaussElimination` doprowadza macierz do postaci schodkowej używając przy tym metody `pivot`. `rank` wyznacza wymiar zadanej macierzy, `transpose` transponuje macierz, `rowToVector` i `columnToVector` zwracają obiekt klasy `vector` o wartościach zadanych odpowiednią kolumną/wierszem macierzy. `eq_res_amount` na podstawie rzędu macierzy oraz macierzy rozszerzonej zadanej za pomocą parametru typu `vector` oblicza ilość rozwiązań układu równań reprezentowanego przez macierz oraz wektor. `vecToMtx` przyjmuje jako parametr obiekt klasy `vector` i tworzy odpowiadającą mu macierz.

### operatory
```C++
    std::vector <T> & operator [] (  int i )  
    const std::vector <T> & operator [] ( int i ) const
    template <typename T>
    matrix <T> operator * ( const vector <T> & v1,  const vector <T> & v2)
    template <typename T>
    matrix <T> operator * ( const matrix <T> & m1, const matrix <T> & m2 )
    template <typename T>
    matrix <T> operator + ( const matrix <T> & m1, const matrix <T> & m2 )
    template <typename T>
    matrix <T> operator - ( const matrix <T> & m1, const matrix <T> & m2 )
    template <typename T>
    std::ostream& operator << ( std::ostream& stream, const matrix <T> & m )
```

dzięki przeładowaniu operatora `[]` dostęp do pól `std::vector` reprezentujących macierz jest dużo wygodniejszy (`mtx[4][2]` zamiast `mtx.mtx[4][2]`), zaimplementowane są dwa operatory `*`, jeden z nich przyjmuje dwa obiekty typu `vector` i zwraca macierz powstałą po ich przemnożeniu, drugi to zwyczajne przemnożenie macierzy.
