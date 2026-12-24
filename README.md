# LeetCode 75 Practice — C#

> **Status:** Secondary practice repository with five standalone .NET 8 console projects. The programs use hard-coded examples and do not include an automated test suite.

This repository records C# solutions written while working through part of the LeetCode 75 study plan. Each exercise lives in its own project and can be reviewed independently.

## Implemented exercises

| Problem | Technique represented | Project |
| --- | --- | --- |
| 1768. Merge Strings Alternately | Two indexes and `StringBuilder` | [`1768. Merge Strings Alternately`](1768.%20Merge%20Strings%20Alternately/) |
| 283. Move Zeroes | In-place compaction followed by zero fill | [`283. Move Zeroes`](283.%20Move%20Zeroes/) |
| 392. Is Subsequence | Forward scan with a pointer into the candidate subsequence | [`392. Is Subsequence`](392.%20Is%20Subsequence/) |
| 724. Find Pivot Index | Running left and right sums | [`724. Find Pivot Index`](724.%20Find%20Pivot%20Index/) |
| 1732. Find the Highest Altitude | Running total and maximum tracking | [`1732. Find the Highest Altitude`](1732.%20Find%20the%20Highest%20Altitude/) |

## Running a project

Prerequisite: .NET 8 SDK.

Run a nested project explicitly, for example:

```powershell
dotnet run --project "1768. Merge Strings Alternately/1768. Merge Strings Alternately.csproj"
```

The root `LeetCode75.csproj` does not build, because it picks up all five programs and finds more than one entry point. Use the nested project files. All five build with the .NET 8 SDK and give the correct answer for the sample input in their `Program.cs`. The repository does not claim that every solution is accepted, optimal, or tested against the full online judge suite.
