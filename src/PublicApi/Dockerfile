# ============================================================
# STAGE 1: BUILD
# Same pattern as Web — SDK image to compile
# ============================================================
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src

# Copy project files for restore caching
COPY ["src/PublicApi/PublicApi.csproj", "src/PublicApi/"]
COPY ["src/ApplicationCore/ApplicationCore.csproj", "src/ApplicationCore/"]
COPY ["src/Infrastructure/Infrastructure.csproj", "src/Infrastructure/"]
COPY ["src/BlazorShared/BlazorShared.csproj", "src/BlazorShared/"]
COPY ["Directory.Packages.props", "."]

# Restore packages
RUN dotnet restore "src/PublicApi/PublicApi.csproj"

# Copy all source code
COPY . .

# Publish in Release mode
RUN dotnet publish "src/PublicApi/PublicApi.csproj" \
    -c Release \
    -o /app/publish \
    --no-restore

# ============================================================
# STAGE 2: RUNTIME
# Small runtime-only image
# ============================================================
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime

WORKDIR /app

COPY --from=build /app/publish .

EXPOSE 80

ENV ASPNETCORE_ENVIRONMENT=Production
ENV ASPNETCORE_URLS=http://+:80

ENTRYPOINT ["dotnet", "PublicApi.dll"]
