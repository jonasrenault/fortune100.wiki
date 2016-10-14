# Tutorial

## Checkout the project

```bash
git clone git@github.com:jonasrenault/fortune100.git
cd fortune100
git checkout step0
npm install
```

## Add a CompanyService

```bash
ng g service company
```

Add imports

```javascript
import { Http } from '@angular/http';
import { Company } from './company';

import 'rxjs/add/operator/toPromise';
```

Inject Http service into constructor

```javascript
private companiesUrl = 'assets/companies.json';  // URL to web api

constructor(private http: Http) { }
```

Write getCompanies method

```javascript
  getCompanies(): Promise<Company[]> {
    return this.http.get(this.companiesUrl)
    .toPromise()
    .then(response => response.json().map(elt => {
      return new Company(elt);
    }))
    .catch(this.handleError);
  }

  private handleError(error: any): Promise<any> {
    console.error('An error occurred', error); // for demo purposes only
    return Promise.reject(error.message || error);
  }
```

## Add a Companies Component 

```bash
ng g component companies
```

Edit the template

```html
<div class="list-group list-group-flush filter-companies">
  <button type="button" class="list-group-item list-group-item-action"
   *ngFor="let company of companies" 
   [ngClass]="{'active': company.checked}" (click)="onSelect(company)">
    {{company.name}}
  </button>
</div>
```

Add imports to the component

```javascript
import { Company } from '../company';
import { CompanyService } from '../company.service';
```

Inject Service into constructor

```javascript
private companies: Array<Company>;
constructor(private companyService: CompanyService) { }
```

Update onInit method

```javascript
  ngOnInit() {
    this.companyService.getCompanies().then((data: Array<Company>) => {
      this.companies = data;
    });
  }
```

Add an onSelect method

```javascript
  public onSelect(company: Company) {
    company.checked = !company.checked;
  }
```

Update the AppComponent template

```html
<app-companies></app-companies>
```

Update the app module

```javascript
import { CompanyService } from './company.service';
...
providers: [
  RadarChartService,
  CompanyService
]
```

## Filter the list

Add a filter input

```html
<div class="row">
      <div class="col-sm-4">
        <input type="text" class="form-control" 
         placeholder="Name" autofocus [value]="name" 
         [formControl]="nameControl">
      </div>
      <div class="col-sm-4">

...

  </div>
</div>
```

Add the parameters to the CompaniesComponent

```javascript
import { FormControl } from '@angular/forms';

...

  private name = '';
  private nameControl = new FormControl();

```

Listen for value changes in ngInit

```javascript
import 'rxjs/add/operator/debounceTime';

...

    this.nameControl.valueChanges.debounceTime(300).subscribe(newValue => {
      this.name = newValue;
      this.filter();
    });
```

Add a filter method

```javascript

  private filteredCompanies: Array<Company>;

...

    this.companyService.getCompanies().then((data: Array<Company>) => {
      this.companies = data;
      this.filteredCompanies = data;
    });

...

  private filter(): void {
    this.filteredCompanies = this.name ? this.companies.filter((c: Company) => {
      return c.name.toLowerCase().indexOf(this.name.toLowerCase()) !== -1;
    }) : this.companies;
  }
```

Update the component template

```html
*ngFor="let company of filteredCompanies"
```

## Add a Chart Component

```bash
ng g component chart
```

Update the template

```html
<div #container class="container"></div>
```

Add imports to the Component

```javascript
import { Component, OnInit, ElementRef, ViewChild, AfterViewInit, OnChanges, Input } from '@angular/core';
import { Company } from '../company';
import { RadarChartService } from '../radar-chart.service';
```

Define properties

```javascript
  @Input() companies: Array<Company>;
  @ViewChild('container') element: ElementRef;

  private htmlElement: HTMLElement;

  constructor(private chartService: RadarChartService) { }
```

Call the service methods

```javascript
  ngAfterViewInit() {
    this.htmlElement = this.element.nativeElement;
    this.chartService.setup(this.htmlElement);
  }

  /**
  * Repopulate the graph when @Input changes
  **/
  ngOnChanges(): void {
    this.chartService.populate(this.companies);
  }
```

Update the Companies Component template

```html
<app-chart [companies]="selectedCompanies"></app-chart>
```

Create the selectedCompanies field

```javascript
private selectedCompanies: Array<Company>;

...

  public onSelect(company: Company) {
    company.checked = !company.checked;
    this.selectedCompanies = this.companies.filter((c: Company) => c.checked);
  }
```