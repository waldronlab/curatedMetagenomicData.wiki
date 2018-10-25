The following steps describe the process needed to add new data to the package; these steps are not necessary to use the resources present in the package.

### Project Source

The source of `curatedMetagenomicData` is hosted on GitHub and is updated periodically. As such, the addition of any new dataset should begin with the most up to date project source. This is accomplished by cloning the repository from GitHub as a new RStudio project (or doing a pull if the project source has been cloned previously). Once cloned, the source should be built and reloaded, a button is found in the build pane of RStudio. This step must be successfully completed before moving on, given that functions used to add new data have relative paths and it will be necessary to view package contents during the process of adding a new dataset.

### Offline High Computational Load Pipeline

This pipeline is provided by one shell script and one Python script, provided and documented [here](https://github.com/waldronlab/curatedMetagenomicData/tree/master/inst/pipeline).

### curatedMetagenomicData Generating Pipeline

Currently the script will not run without loading dplyr so you should `install.packages("dplyr")` (if not already installed) and then `library(dplyr)`. 

There are numerous functions used in data processing that must be loaded to add a new dataset to the package. These functions and the packages they depend can be loaded quickly by sourcing the `make-data.R` script in `./inst/scripts` as follows:

```
source("./inst/scripts/make-data.R")
```

The script will load all the suggested packages listed in the `DESCRIPTION` file and add all the functions in `./data-raw` to the global environment; If a package is not installed, the function will download and install it using `BiocInstaller`. Once the `Suggests` packages and the `./data-raw` functions are loaded it will be possible to process input files.

### Input Files

Input files are `*.tar.gz` files sourced from `HUMAnN2` & `MetaPhlAn2` outputs with the expectation of a specific directory structure. An example directory structure from which an actual dataset was created is shown below. The name of each directory is used in the creation of its related data product, with `*.tsv` (tab separated values) files representing each sample. Additionally, a `metadata.tsv` file containing phenotype data is expected in the `metadata` directory. The `*.tar.gz` of the directory structure shown below (i.e. `LomanNJ_2013_Mi.tar.gz`) would represent the input file needed to create `ExpressionSet` objects.

```
LomanNJ_2013_Mi/
├── genefamilies_relab
│   ├── OBK1122.tsv
│   ├── OBK1196.tsv
│   ├── OBK1253.tsv
│   ├── OBK2535.tsv
│   ├── OBK2638.tsv
│   ├── OBK2723.tsv
│   ├── OBK4096.tsv
│   ├── OBK4328.tsv
│   └── OBK4961.tsv
├── marker_abundance
│   ├── OBK1122.tsv
│   ├── OBK1196.tsv
│   ├── OBK1253.tsv
│   ├── OBK2535.tsv
│   ├── OBK2638.tsv
│   ├── OBK2723.tsv
│   ├── OBK4096.tsv
│   ├── OBK4328.tsv
│   └── OBK4961.tsv
├── marker_presence
│   ├── OBK1122.tsv
│   ├── OBK1196.tsv
│   ├── OBK1253.tsv
│   ├── OBK2535.tsv
│   ├── OBK2638.tsv
│   ├── OBK2723.tsv
│   ├── OBK4096.tsv
│   ├── OBK4328.tsv
│   └── OBK4961.tsv
├── metadata
│   └── metadata.tsv
├── metaphlan_bugs_list
│   ├── OBK1122.tsv
│   ├── OBK1196.tsv
│   ├── OBK1253.tsv
│   ├── OBK2535.tsv
│   ├── OBK2638.tsv
│   ├── OBK2723.tsv
│   ├── OBK4096.tsv
│   ├── OBK4328.tsv
│   └── OBK4961.tsv
├── pathabundance_relab
│   ├── OBK1122.tsv
│   ├── OBK1196.tsv
│   ├── OBK1253.tsv
│   ├── OBK2535.tsv
│   ├── OBK2638.tsv
│   ├── OBK2723.tsv
│   ├── OBK4096.tsv
│   ├── OBK4328.tsv
│   └── OBK4961.tsv
└── pathcoverage
    ├── OBK1122.tsv
    ├── OBK1196.tsv
    ├── OBK1253.tsv
    ├── OBK2535.tsv
    ├── OBK2638.tsv
    ├── OBK2723.tsv
    ├── OBK4096.tsv
    ├── OBK4328.tsv
    └── OBK4961.tsv
```

Currently (June 2018) the canonical source for processed datasets is Amazon S3 bucket:

```
s3://curatedmetagenomics.bioconductor.org
```

There is a copy on the wallabe4 server in the Waldron lab at `/data/16tb/cmd/curatedMetagenomicData_r003`.

### `ExpressionSet` Objects

`ExpressionSet` objects are created, serialized, and saved using the `make_data()` function. A single argument, `tar_gz_file`, representing the path of `*.tar.gz` file is passed to the function. For example:

```
make_data("~/LomanNJ_2013_Mi.tar.gz")
```

Internally the `make_data()` function will unzip the file into the `./tmp` directory of the package and read in the sample and experiment data. The process happens in parallel and will take minutes to hours depending on CPU cores and the number of samples within the dataset. Once read in, the samples and metadata and processed and coerced into `ExpressionSet` objects. These objects are then split into smaller `ExpressionSet` objects by bodysite and saved as compressed `Rda` files in the `./uploads` directory of the package.

### Version Numbers
After running `make_data()`, it is necessary to run `add_version_number()` which prepends dates to the file names as well as the Title column in `.inst/extdata/metadata.csv`. This function does not require any arguments.

### `ExpressionSet` Documentation

`ExpressionSet` objects are documented using the `make_data_documentation()` function, which does not require any arguments. This is because the `make_data()` function produced `ExpressionSet` objects for each dataset in the `./uploads` directory. Following from this assumption, dataset specific `*.Rd` man pages are created using `roxygen2` in two steps. First, the `make_data_documentation()` function loads each `ExpressionSet` object and serializes information for the man page. Second, the serialized information is used to write a `*.R` file of roxygen comments for each dataset & data type. Finally, as `roxygen2` is run (e.g. `devtools::document()`), the roxygen comments become `*.Rd` man pages to document each `ExpressionSet` object.

### `ExperimentHub` Metadata

As per the `ExperimentHub` specifications, a `metadata.csv` file is needed to document each data resource the package provides; this file is created or augmented using the `make_metadata()` function. Much like the `make_data_documentation()` function, no arguments are required because the package directory structure can be assumed. Internally the function is also similar to the `make_data_documentation()` function in that it reads in each `ExpressionSet` object and serializes the information as required in the `metadata.csv` file. In the final step of the `make_metadata()` function a line for each `ExpressionSet` is written to the `metadata.csv` file. It is important to note that this process does not overwrite the existing file and that is the desired behavior. In such a way, new resources can be added to the package without any changes to the older resources.

### `ExperimentHub` Upload

Finally, as a convenience, a function, `make_upload()`, has been added to the package to make the uploading of resources to AWS S3 as simple as issuing a shell command. Again, the function requires no arguments, as directory structure is established within the package. The `make_upload()` function itself creates a shell script, `upload2AWS.sh`, in the `./exec` directory. When run, the script uploads all the objects in the `./uploads` directory to the AWS S3 bucket provided by `BioConductor`. However, please note that it is necessary to have authorization credentials for the AWS S3 bucket in order for the upload to work.

### Too Long; Didn't Read (tl;dr) Steps
1. Install `install.packages("dplyr")` and load dplyr `library(dplyr)`.
2. Run the pipeline script `source("./inst/scripts/make-data.R")`.
3. Run `make_data()` on each `*.tar.gz` file. For instance, `make_data("~/LomanNJ_2013_Mi.tar.gz")`.
4. Run `add_version_number()`. No arguments needed.
5. Run `make_data_documentation()`. No arguments.
6. Run `make_metadata()`. No arguments.
7. Finally use `make_upload()` (no arguments again). This will create a script `exec/upload2AWS.sh` that uploads the expressionsets in the `./uploads` directory to the AWS S3 bucket. Run it by doing `cd exec/; exec/upload2AWS.sh`. You must have credentials for the s3://experimenthub/curatedMetagenomicData/ bucket for this to work (arranged through Lori Shepherd of the Bioconductor core team).
