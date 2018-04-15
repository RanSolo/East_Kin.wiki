## Code Challenge

## Given you’re passed an empty string (no jobs), the result should be an empty sequence.

``` 
def sort_jobs_by_dependancies(jobs, jobs_with_dependancies)
    if jobs.empty?
      'empty'
```

[![https://gyazo.com/18f0d856ac3a531212e82f60d3d4d764](https://i.gyazo.com/18f0d856ac3a531212e82f60d3d4d764.png)](https://gyazo.com/18f0d856ac3a531212e82f60d3d4d764)

## The result should be a sequence consisting of a single job a.
```
elsif jobs.count == 1
      jobs[0].name
    elsif jobs_with_dependancies.empty?
      jobs.map(&:name).join ', '
    elsif jobs_with_dependancies.present?
      dep_helper(jobs, jobs_with_dependancies, result = [])
      result.map(&:name).uniq.join ', '
    end
  end 
[![https://gyazo.com/17d35e3e37170c5072dc8cb5fcc4baf2](https://i.gyazo.com/17d35e3e37170c5072dc8cb5fcc4baf2.png)](https://gyazo.com/17d35e3e37170c5072dc8cb5fcc4baf2)

## The result should be a sequence containing all three jobs abc in no significant order.

[![https://gyazo.com/634204ac0df8358ed6668133cf3a3380](https://i.gyazo.com/634204ac0df8358ed6668133cf3a3380.png)](https://gyazo.com/634204ac0df8358ed6668133cf3a3380)

## The result should be a sequence that positions c before b, containing all three jobs abc.

[![https://gyazo.com/123d8ab929a477473e0905c0fb10787f](https://i.gyazo.com/123d8ab929a477473e0905c0fb10787f.gif)](https://gyazo.com/123d8ab929a477473e0905c0fb10787f)

## The result should be a sequence that positions f before c, c before b, b before e and a before d containing all six jobs abcdef.

[![https://gyazo.com/65ea515de7f309bb6562b728b5c43f1d](https://i.gyazo.com/65ea515de7f309bb6562b728b5c43f1d.png)](https://gyazo.com/65ea515de7f309bb6562b728b5c43f1d)

## The result should be an error stating that jobs can’t have circular dependencies.

[![https://gyazo.com/860a58b7433935d4131a83897dd8fe37](https://i.gyazo.com/860a58b7433935d4131a83897dd8fe37.png)](https://gyazo.com/860a58b7433935d4131a83897dd8fe37)

## Cannot depend on themselves.

[![https://gyazo.com/f7d3506a7f60c5fd8873d24c4a5acf05](https://i.gyazo.com/f7d3506a7f60c5fd8873d24c4a5acf05.gif)](https://gyazo.com/f7d3506a7f60c5fd8873d24c4a5acf05)











