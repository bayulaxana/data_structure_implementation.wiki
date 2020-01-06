## Struktur Node

```c
typedef struct snode_t {
    int data;
    struct snode_t *next;
} SListNode;
```

## Struktur Dasar

```c
typedef struct slist_t {
    unsigned _size;
    SListNode *_head;
} SinglyList;
```


## Fungsi Tersedia

Semua fungsi yang tersedia pada implementasi **Singly Linked List** ini menggunakan awalan **`slist_[...]`**.

- ### **slist_init()**
    ```c
    void slist_init(SinglyList *list);
    ```    
    Berfungsi untuk menginisialisasi objek **Singly Linked List** baru.

- ### **slist_isEmpty()**
    ```c
    bool slist_isEmpty(SinglyList *list);
    ```
    Memeriksa apakah sebuah list kosong atau tidak. Jika kosong akan me-return `true`, sebaliknya jika tidak kosong akan me-return `false`.

- ### **slist_pushFront()**
    ```c
    void slist_pushFront(SinglyList *list, int value);
    ```
    Menambahkan satu data baru dari depan list.

- ### **slist_popFront()**
    ```c
    void slist_popFront(SinglyList *list);
    ```
    Menghapus satu data yang berada pada posisi paling depan.

- ### **slist_pushBack()**
    ```c
    void slist_pushBack(SinglyList *list, int value);
    ```
    Menambahkan satu data baru dari belakang list.

- ### **slist_popBack()**
    ```c
    void slist_popBack(SinglyList *list);
    ```
    Menghapus satu data yang berada pada posisi paling belakang.

- ### **slist_front()**
    ```c
    int slist_front(SinglyList *list);
    ```
    Mendapatkan data yang berada pada posisi paling depan. Jika list kosong, akan me-return angka 0.

- ### **slist_back()**
    ```c
    int slist_back(SinglyList *list);
    ```
    Mendapatkan data yang berada pada posisi paling belakang. Jika list kosong, akan me-return angka 0.

