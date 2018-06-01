Support for importing from additional issue trackers is added by extending the import module in `webapp/src/app/import`.

### Create the convert service

In `webapp/src/app/import` add a folder called `import-[source]` where `[source]` is the name of the issue tracker. Use `ng generate service convert-[source]` to generate a service template, then implement `ConvertService`:

```Typescript
@Injectable()
export class ConvertGithubService implements ConvertService {
  constructor() { }

  importProject(ownerName: string, projectName: string): Observable<TrackForeverProject> {
    // TODO fetch and convert a Github project into a Track Forever project
  }
}
```

#### Converting to a TrackForeverProject

- After initializing the rest of a project or issue's fields, use the following to assign the hash field:

```Typescript
project.hash = SyncService.getHash(project, false);
issue.hash = SyncService.getHash(issue, false);
```

- The `prevHash` fields should be initialized empty.

- The `source` field should be consistent with the source name in `ImportOptions` in `import/import-page/import-page.component.ts`.

- The `timeCreated`, `timeUpdated`, and `timeClosed` fields are UNIX timestamps in seconds.

- The `id` field of each issue should match its key in the issues map. 

### Create the import component

Use `ng generate component import-[source]-form` in the same folder to generate an import component, and extend `ImportComponent`. The Typescript file for this component should be short and look something like this:

```Typescript
@Component({
  selector: 'app-import-github',
  templateUrl: './import-github-form.component.html',
  styleUrls: ['./import-github-form.component.css'],
  providers: [
    ImportService,
    {
      provide: ConvertService,
      useClass: ConvertGithubService
    }
  ]
})
export class ImportGithubFormComponent extends ImportComponent {
  ownerName: string;
  projectName: string;

  constructor(importService: ImportService) {
    super(importService);
  }

  onSubmit(): void {
    this.importProject(this.ownerName, this.projectName);
  }
}
```

The `useClass: ConvertGithubService` tells the generic `ImportService` to use the issue tracker-specific converter when importing. The component itself should generally be a form that takes inputs required to import a project (e.g. owner name and project name) and calls import project when submitted. The `ImportComponent` superclass will automatically display errors during import and redirect to the new project when complete.

### Create the module

In the same folder, create a module that declares and exports the component:

```Typescript
@NgModule({
  declarations: [ ImportGithubFormComponent ],
  exports: [ ImportGithubFormComponent ],
  imports: [
    CommonModule,
    FormsModule,
  ]
})
export class ImportGithubModule { }
```

### Register the new import module

- Add to the imports list in `ImportModule` the new `Import[source]Module`
- Add to `ImportOptions` in `import/import-page/import-page.component.ts` another field with the name of the issue tracker
- Add to `import/import-page/import-page.component.html` another line to the `#switch` div that looks like this: 

```HTML
<app-import-[source] *ngSwitchCase="options.[sourceName]" 
                     (working)="onWorking($event)"
                     (complete)="onComplete($event)"
                     (error)="onError($event)"></app-import-[source]>
```