## vector (template)
```
template <typename T>
class vector
```
obiekty klasy `vector` symbolizują wektor matematyczny dowolnego wymiaru. Reprezentacją wektora jest `std::vector <T> vec;`

### konstruktory
 ```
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