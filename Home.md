Welcome to the UdemyAcceleratedSpringBootMongoDb wiki!

Section 2 : First App in angular - Creating First App in Angular
----------------------------------------------------------------

Developing angular UI for this project

Angular cli commands and worspace details below.

PS D:\angular_springboot\angular8-springboot-mongo> npm install @angular/cli -g
Executed below cmd in 

D:\angular_springboot>ng new springboot-mongo-crud --style=scss --routing --skip-install

Installs all dependencies present in  package.json file
D:\angular_springboot\springboot-mongo-crud>npm install

Otherwise getting error
D:\angular_springboot>npm install
npm WARN saveError ENOENT: no such file or directory, open 'D:\angular_springboot\package.json'
npm WARN enoent ENOENT: no such file or directory, open 'D:\angular_springboot\package.json'

Removed default detail in app.component.html and added some H1 tags with details. It uses node.js to load
D:\angular_springboot\springboot-mongo-crud>ng serve --open

default to http://localhost:4200/   if u want to change different port

D:\angular_springboot\springboot-mongo-crud>ng serve --open=5200

Section 2 : First App in angular - Adding Bootstrap
----------------------------------------------------

Install BootStrap and it dependents jquery,popper.js, bootstrap so install jquery first

D:\angular_springboot\springboot-mongo-crud>npm install jquery --save 

--save  automatically saves  in package.json 

D:\angular_springboot\springboot-mongo-crud>npm install popper.js --save
D:\angular_springboot\springboot-mongo-crud>npm install bootstrap --save  (installs css and js files of bootstrap)
D:\angular_springboot\springboot-mongo-crud>npm install font-awesome --save

Modifying angular.json file to use bootstrap

"styles": [
              "src/styles.scss"
            ],
            "scripts": []
          }


to 

Stop and open  ng serve --open as  angular.json, for troubleshooting error  press F12 

Added detail in app.component.hmtl from https://github.com/Harsha-Global/harsha-components/blob/master/src/app/app.component.html


Adding routing
---------------

Need to install "@angular/router": "~10.1.3" which adds this to package.json

1. define base url in  index.html
<base href = "/">  - it points to which ever base url our application runs

2. To add route replace href to routerLink in  app.component.hmtl
<a class="nav-link" href="#">Dashboard</a>  replace href to routerLink 
<a class="nav-link" routerLink="dashboard">Dashboard</a>

3. Add <router-outlet> </router-outlet> in app.component.html

<div class="container-fluid">
   <router-outlet> </router-outlet>     
</div>

4. Create a component > D:\angular_springboot\springboot-mongo-crud>ng g component Dashboard

D:\angular_springboot>ng new springboot-mongo-crud --style=scss --routing --skip-install
5. Define routers  in app-routing.module.ts  (this is created automatically as we --routing) 

6. on click of  dashboard the Dashboard component is now loaded.


Create a Service
-----------------
D:\angular_springboot\springboot-mongo-crud>ng g service Legosets

Create a model to store details fetched from database table
------------------------------
D:\angular_springboot\springboot-mongo-crud>ng g class Lego  (Lego the name of my class)

Create a component
--------------------
D:\angular_springboot\springboot-mongo-crud>ng g component LegoSets


in app.component.html add the route 

<li class="nav-item">
                <a class="nav-link" routerLink="legos">LegoSets</a>
            </li>
define service to invoke lego spring boot rest endpoint from LegosetsService

 getAllLegos() : Observable<Lego[]>{
    return this.httpClient.get<Lego[]>("http://localhost:8082/legostore/api/all");
  }

Import and execute LegosetsService from LegoSetsComponent

 ngOnInit(): void {
    this.LegosetsService.getAllLegos().subscribe(

      (response : Lego[]) => {
        this.legos = response;
      }
    );
  }

In lego-sets.component.html display

<tbody>

                <tr *ngFor="let lego of legos">
                    <td>{{lego.Id}}</td>
                    <td>{{lego.Name}}</td>
                </tr>
            </tbody>
