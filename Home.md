Welcome to the mass_link_downloder wiki!


1. Initialize a Go Module
In your project directory, run:

sh
Copiar código
go mod init your_module_name
Replace your_module_name with a name for your module. This command will create a go.mod file in your project directory.

2. Install Dependencies
After initializing the module, you can install dependencies using go get:

sh
Copiar código
go get github.com/spf13/viper
go get github.com/schollz/progressbar/v3
go get golang.org/x/exp/slog