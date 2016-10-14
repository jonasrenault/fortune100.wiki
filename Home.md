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

```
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