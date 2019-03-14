# Parallel IO

HDF5 is a low level IO library.

Other libraries which are built on top of hdf5 or for-fill the same job:

**Silo**:
* built on top of hdf5.

**Exodus**:
* Un-structured grids.
* Built on top of NetCDF.

**eXtensible Data Model and FOrmat** (XDMF).

**XIOS** (XML IO Server).
* Hearily used in the climate community.

---

## I/O libraries

Two main libraries:
* hdf5
* NetCDF

---

## Serial HDF5

A hdf5 file is built on groups which are a structure containing instances of zero or more groups or datasets.

A hdf5 dataset is a multidimensional array of data elements and is defined by: name, datatype (atomic, composite), dataspaces (rank, sizes, max size etc..), storage layout (contiguous, compact, chunked).

---

### API

High level and low level. High level are short cuts: Dimension scale (H5DS) used for units of the data. Lite (H5LT) simple write of dataset in one line. Image (H5IM) write images in one cell. Table (H5TB) allows for represent data as database (not well implemented in hdf5 by default).

Finally Packet which will be covered now.

* H5F file
* H5G Group
* H5S dataspaces
* H5D dataset

#### Data ordering (c vs Fortran)

From the point of view of hdf5, language syntax is the only difference.

---

### Variable c types

* hid_t: handler for any hdf5 objects
* hsize_t: type used for data
* herr_t: error handler

---

### File create

```c
file = H5Fcreate("example.h5", H5F_ACC_TRUNC, H5P_DEFAULT, H5P_DEFAULT);
```

"example.h5": file name
H5F_ACC_TRUNC: File creation
H5P_DEFAULT: file creation property list.

---

### Dataspace creation

```c
dimsf[0] = NY;
dimsf[1] = NX;
dataspace = H5Screate(RANK, dimsf, NULL);
```
RANK: dataset dimensional.
dimsf: dimension size.
NULL: specify max size.
```c
dataset = H5Dcreate(file, "IntArray", H5T_NATIVE_INT, dataspace, H5P_DEFAULT, H5P_DEFAULT, H5P_DEFAULT);
```
file: HDF5 object.
IntARRY: dataset name.
H5T_NATIVE_INT: type of the data the dataset will contain.
H5P_DEFAULT: default options.

---

### HDF5 native types

Predefined datatypes, tw of them:
**STANDARD**: e.g. H5T_IEEE_F32BE means IEEE 32 bit float with Big representation.

**NATIVE**: Alias to the STANDARD with depend of the platform of compilation, means you don't need to know which are the correct STANDARD types to uses and also allows for portability.

**ATOMIC**: finest grain of manipulation possible with HDF5
**COMPOSITE**: an aggregation of one of more data types.

---

### Dataset writing

```c
status = H5Dwrite(dataset, H5T_NATIVE_INT, H5S_ALL, H5S_ALL, H5P_DEFAULT, data);
```
dataset: object representing the dataset to write.
H5S_ALL: I want to write everything.
data: buffer containing data to write.

HDF5 will do the translation if you use a different type from that of the data set.

---

### Closing objects

```c
H5Sclose(dataspace);
H5Dclose(dataset);
H5Fclose(file); // This should flush the data. Can also use H5Flush().
```
This is good practice to avoid memory leaks. If files are opened at the start of simulations and then not closed, if the simulation crashes, the file maybe corrupted.

---

### Selecting data subsets

#### Concepts of start, stride, cont and block

**start**: start location of the hyperslab
**stride**: the integer separation of elements to select.
**cont**: how many rows/columns to select.
**block**: size of data.

Each of these are a vector of length equal to the dimension of the dataset.

These concepts are also used for the parallel IO.

---

### What is a dataspace?

different dataspaces:
* **Null**: contain nothing
* **Scalar**
* **Simple**:
    - rank
    - current size
    - maximum size (can be unlimited).
* **Selections**: subset of dataset.

For example, dataspaces can be used to alter the dimensionality of the data: 2D -> 1D by selection.

```c
hid_t space_id;
hsize_t dim[2], start[2], cont[2];
hsize_t *stride=NULL, *block=NULL;

dims[0] = ny; dims[1] = nx;
start[0] = 2; start[1] = 1;
count[0] = 6; count[1] = 4;

space_id = H5Screate(2, dims, NULL);
status = H5Sselect_hyperslab(space_id, h5S_SELECT_SET, start, stride, cont, block);
```

stride, block arrays are considered as 1 if NULL is passed.

```c
status = H5Sselect_hyperslab(space_id_mem, h5S_SELECT_SET, start_mem, stride_mem, count_mem, block_mem);
status = H5Sselect_hyperslab(space_id_disk, h5S_SELECT_SET, start_disk, stride_disk, count_disk, block_disk);
status = H5*write(dataset, H5T_NATIVE_INT, space_id_mem, space_id_disk , H5P_DEFAULT, data);
```
---

### HDF5 cmd tools

hdf5 files are non-human readable so there are some tools to help, the three main tools are: **h5ls**, **h5dump**, **h5diff**.

---

## Parallel HDF5

Parallel HPC systems covered here:
* Shared memory.
* Distributed memory.

In the context of this course MPI will be used to handle communication between threads.

Four classes of communications:
* Collective
* Point-to-Point
* Blocking
* Non-Blocking

---

### Parallel file systems

Separation between Meta-data and file blocks. As one file can be sorted across multiple drives, the bandwidth of all the drives can be leveraged to write the file in a parallel (and therefore faster) way. This is know as striping the file, i.e. the file is divided into strips. The application will only see a serial file system however.

#### An example:

Let us consider a 2D structured array, the array is of size $S \times S$, a block-block distribution is used with $P=p_xp_y$ cores

A single distributed data is separated into different files, with the method of spreading out depending on the number MPI-processes. i.e. one file per MPI rank. This can lead to greater post-processing and a large number of files. It is however easy to implement.

---

### MPI-IO

MPI implementation takes care of actually writing a single contiguous file on disk from the distributed data. Result is identical as the gather + POSIX file. MPI-IO performs the gather operation within the MPI implementation.

The advantages are:
* No more memory limitation
* Single resulting file.

The disadvantages are:
* Definition of MPI derived types
* Performance linked to MPI library

| Positioning | Synchronism | Coordination |  |
| --- | --- | --- | --- |
|   |   | Non collective | Collective |
| Explicit offsets | Blocking | MPI_FILE_READ_AT MPI_FILE_WRITE_AT | MPI_FILE_READ_AT_ALL MPI_FILE_WRITE_AT_ALL |
| |Non blocking & Split call | MPI_FILE_IREAD_AT MPI_FILE_IWRITE_AT | MPI_FILE_READ_AT_ALL_BEGIN MPI_FILE_READ_AT_ALL_END MPI_FILE_WRITE_AT_ALL_BEGIN MPI_FILE_WRITE_AT_ALL_END |
| Individual file pointers | Blocking | MPI_FILE_READ MPI_FILE_WRITE | MPI_FILE_READ_ALL MPI_FILE_WRITE_ALL |
|  | Non blocking & Split call | MPI_FILE_IREAD MPI_FILE_IWRITE | MPI_FILE_READ_ALL_BEGIN MPI_FILE_READ_ALL_END MPI_FILE_WRITE_ALL_BEGIN MPI_FILE_WRITE_ALL_END |
| Shared file pointers | Blocking | MPI_FILE_READ_SHARED MPI_FILE_WRITE_SHARED | MPI_FILE_READ_ORDERED MPI_FILE_WRITE_ORDERED |
| | Non blocking & Split call | MPI_FILE_IREAD_SHARED MPI_FILE_IWRITE_SHARED | MPI_FILE_READ_ORDERED_BEGIN MPI_FILE_READ_ORDERED_END MPI_FILE_WRITE_ORDERED_BEGIN  MPI_FILE_WRITE_ORDERED_END |

---

### Parallel HDF5

Parallel hdf5 attempts to automate this process for you, in a _pain-free_ mannar.

The main properties are:
* Built on top of MPI-IO
* Data distribution is described thanks to HDF5 hyper-slices
* Result is a single portable HDF5 file

Pros:
* Easy to develop
* Single portable file

Cons:
* Maybe some performance issues

---

### Examples of MPI IO technology

Scientific results / diagnostics:
* Multiple POSIX files in ASCII or binary MPI-IO
* pHDF5
* XIOS

Restart files:
* SIONlib
* ADIOS

| | Abstraction | API | Purpose | Hardware | Format | Single/multi File | Online Post-processing |
| --- | --- | --- | --- | --- | --- | --- | --- |
| POSIX | Stream | Imperative | General | No | Binary | Multi | No |
| MPI-IO | Stream | Imperative | General | No | Binary | Single | No |
| pHDF5 | Object | Imperative | General | No | HDF5 | Single/Multi | No |
| XIOS | Object | Declarative | General | No | NetCDF/HDF5 | Single | Yes |
| SIONlib | Stream | Imperative | General | No | Binary | Multi++ | No |
| ADIOS | Object | Decl./Imp | General | Yes | NetCDF/HDF5 | Single/Multi | Yes |
| FTI | Object | Declarative | Specific | Yes | Binary | N.A | No |

---

