## imaginary (template)
```C++
template <typename T>
class imaginary
```
obiekty klasy imaginary reprezentują liczby zespolone o części rzeczywistej `T rz` i urojonej `T im` dowolnego typu `T`

### konstruktory
```C++
    imaginary ( )
    : rz { 0 },
    im { 0 }
    { }
    
    imaginary (T rz)
    : rz { rz },
    im { 0 }
    { }
    
    imaginary (T rz, T im)
    : rz { rz },
    im { im }
    { }
    
    imaginary (const imaginary<T> & i)
    : rz {i.rz},
    im {i.im}
    { }
```
podobnie jak w przypadku klasy `rational` obiekt klasy `imaginary` może być zadany bez parametry i być równy 0, z jednym parametrem `T rz` oraz dwoma `T rz` i `T im`, które przyporządkowują odpowiednie wartości częściom rzeczywistym i urojonym. Występuje także copy constructor.

### metody
```C++
template <typename T>
T abs (const imaginary <T> & im)
{
    return im.rz * im.rz + im.im * im.im;
}
```
metoda abs używana jest wyłącznie do Eliminacji Gaussa aby pola o wartości `0` były na samym dole macierzy. Z tego względu `abs` dla `imaginary` może polegać wyłącznie na policzeniu sumy kwadratów części rzeczywistej i urojonej, dzięki czemu naturalny porządek na wynikach ustawi obiekty klasy `imaginary` równe 0 jako najmniejsze.

### operatory
```C++
    void operator += (const imaginary <T> & i)
    void operator -= (const imaginary <T> & i)
    void operator *= (const imaginary <T> & i)

    template <typename T>
    imaginary <T> operator + (const imaginary <T> & im1, const imaginary <T> & im2)

    template <typename T>
    imaginary <T> operator - (const imaginary <T> & im1, const imaginary <T> & im2)
     . .
     . .
     . .
    template <typename T>
    std::ostream& operator << ( std::ostream& stream, const imaginary <T> & im1 )
```
liczne operatory umożliwiające operacje na liczbach zespolonych.