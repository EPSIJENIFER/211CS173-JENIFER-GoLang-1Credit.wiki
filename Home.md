Step 1:Have to install VS code in your system
![vs](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/20d0ee82-68c3-4d8a-bee7-42b7c789221d)
Step 2:Install Golang and check the version
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/60bff55c-acf3-466f-9826-1767fe35a182)

![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/203b4e96-8c7a-464c-8169-f8d6669efbd4)
Step 3:Install Go extension in VS code
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/afc722d6-62d0-47c4-9d35-0f4491f8ef90)
Step 4:Install Docker Desktop
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/5e1371fe-fa33-4f87-bf85-9e4b7a77f7c9)
Step 5:Install Postman
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/23950dad-ea68-4107-b8d0-69922ec84520)
Step 6: Create a file main.go
Step 7: Code for main.go

`package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Jenifer K")
	})
	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376211CS173")
	})
		http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "CSE")
	})
		http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Black")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
`
Step 8:run the code by using the command "go run main.go"
Step 9:view the result using localhost:8080/name
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/028a77fc-3aa5-4c6a-8ae7-6f5981b21e00)
Step 10: Using Postman using the "get" command.
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/ef68f7e6-44d3-4c75-ab66-d275e0f05f51)
Step 11:check docker version1. 
Step 12:Creating images, and executing some commands.
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/0233f60d-84d7-462d-b867-9d3eeb7adf41)
Step 13:Crete docker file
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/6f674726-0a53-49eb-9344-1d706d502677)
Step 14:docker build . -t jeniferepsi/7376211cs173
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/e2205567-10b7-49dd-8a7c-89d32c0dce4e)
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/ba771acb-3f1b-44a5-aed6-484253e8252d)
Step 15:Creating new docker file
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/bf0b0c74-5463-4d7f-9495-2ae15f04c9a1)
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/00c75317-e8ea-48f0-8300-02db94d573c7)
Step 16:excecute commands like docker images, docker login, docker push multistage-file
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/25ec460c-cdc0-451c-9e03-0aeca4d3a2fe)
Step 17:Created a image in docker hub
![image](https://github.com/EPSIJENIFER/211CS173-JENIFER-GoLang-1Credit/assets/115576011/c4484389-a195-4e32-81ee-05d18de632bc)















