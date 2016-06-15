## vector (template)
```C++
template <typename T>
class vector
```
obiekty klasy `vector` symbolizują wektor matematyczny dowolnego wymiaru. Reprezentacją wektora jest `std::vector <T> vec;`

### konstruktory
 ```C++
    vector ( )
    {
        vec = std::vector <T> ();
    }
        
    vector ( std::initializer_list <T> init )
    {
        for (auto i = init.begin() ; i != init.end() ; ++ i)
        {
            vec.push_back(*i);
        }
    }
    
    vector ( const vector <T> & v )
    {
        vec = v.vec;
    }
    
    vector ( const std::vector <T> & v)
    {
        vec = v;
    }
```
Podobnie jak w pozostałych klasach obiekty klasy `vector` mogą być zadane na wiele sposobów, w tym poprzez `std::initializer_list` dostępną od standardu C++ 11 [std::initializer_list](http://en.cppreference.com/w/cpp/utility/initializer_list)

### metody
```C++
    double length () const

    template <typename T>
    T dot_product (const vector <T> & v1, const vector<T> & v2)
```
metoda `length` oblicza długość wektora. `T dot_product` oblicza iloczyn skalarny wektorów `v1` i `v2`

### operatory
```C++
    T& operator [] (  int i )  
    const T& operator [] ( int i ) const
    void operator += (const vector & v)
    void operator -= (const vector & v)

    template <typename T>
    vector <T> operator + (const vector <T> & v1, const vector <T> & v2)
...
...
...
    template <typename T>
    std::ostream& operator << ( std::ostream& stream, const vector <T> & v )
```
podobnie jak w innych klasach występują tu typowo matematyczne operatory. Ponadto przeładowany operator `[]` pozwala na wygodniejszy dostęp do pola `std::vector <T> vec` - zamiast `v.vec[0]` można napisać `v[0]`.

