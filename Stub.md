NOTE: WIP
```
import { HttpClient } from '{PATH_TO_HTTP_CLIENT}';
import { of } from 'rxjs';

import { SampleService } from '{PATH_TO_SERVICE}';

describe('SampleTestComponent', () => {
  let sampleTestComponent; // the component under test.
  ...

  // Stubs
  let sampleServiceStub: Stub<SampleService>
  let httpClientStub: Stub<HttpClient>;

  // Mocks

  // Optional mock values to be initialized within sampleServiceStub.
  // Note that Stub will automatically add all SampleService's methods as jest bare spies.
  let sampleServiceMocks = {
    sampleServiceAttributeA: 'mockValueA'
    sampleServiceAttributeB: 'mockValueB'
    sampleServiceObservable$: of('someValue')
  };

  ...

  beforeEach(() => {
    ...

    sampleServiceStub = new Stub(SampleService, sampleServiceMocks)
    httpServiceStub = new Stub(HttpClient);

    sampleTestComponent = new ClassUnderTest(sampleServiceStub, httpServiceStub)
  
    ...

  }));

  it('should retrieve resource A', () => {
  
  })

```