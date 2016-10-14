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
  <button type="button" class="list-group-item list-group-item-action" *ngFor="let company of companies" [ngClass]="{'active': company.checked}" (click)="onSelect(company)">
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
