# Labs

This page serves as a repository of experiments that are not yet decided or finalized.

## Extension Methods

```csharp
namespace LightResults;

public static class ResultExtensions
{
    public static Result Then(this Result result, Func<Result> next)
    {
        if (result.IsSuccess())
            return next();
        return result;
    }

    public static Result<T2> Then<T, T2>(this Result<T> result, Func<T, Result<T2>> next)
    {
        if (result.IsSuccess(out var value))
            return next(value);
        return result.AsFailure<T2>();
    }

    public static Task<Result> ThenAsync(this Result result, Func<Task<Result>> next)
    {
        if (result.IsSuccess())
            return next();
        return Task.FromResult(result);
    }

    public static Task<Result<T2>> ThenAsync<T, T2>(this Result<T> result, Func<T, Task<Result<T2>>> next)
    {
        if (result.IsSuccess(out var value))
            return next(value);
        return Task.FromResult(result.AsFailure<T2>());
    }

    public static void Resolve(this Result result, Action onSuccess, Action<IError> onFailure)
    {
        if (result.IsFailure(out var error))
        {
            onFailure(error);
            return;
        }
        onSuccess();
    }

    public static void Resolve<T>(this Result<T> result, Action<T> onSuccess, Action<IError> onFailure)
    {
        if (result.IsSuccess(out var value, out var error))
        {
            onSuccess(value);
            return;
        }
        onFailure(error);
    }

    public static Task ResolveAsync(this Result result, Func<Task> onSuccess, Func<IError, Task> onFailure)
    {
        if (result.IsFailure(out var error))
            return onFailure(error);
        return onSuccess();
    }

    public static Task ResolveAsync<T>(this Result<T> result, Func<T, Task> onSuccess, Func<IError, Task> onFailure)
    {
        if (result.IsSuccess(out var value, out var error))
            return onSuccess(value);
        return onFailure(error);
    }

    public static Task<Result> ThenAsync<T>(this Result<T> result, Func<T, Task<Result>> next)
    {
    	if (result.IsSuccess(out var value))
    		return next(value);
    	return Task.FromResult(result.AsFailure());
    }
    
    public static Result Then<T>(this Result<T> result, Func<T, Result> next)
    {
    	if (result.IsSuccess(out var value))
    		return next(value);
    	return result.AsFailure();
    }
}
```