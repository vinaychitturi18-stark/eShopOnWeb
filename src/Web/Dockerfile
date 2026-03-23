# ============================================================
# STAGE 1: BUILD
# We use the full SDK image here because we need the compiler
# Think of this as your "build machine"
# ============================================================
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

# Set the working directory inside the container
# All following commands run from here
WORKDIR /src

# Copy project files first (before source code)
# Why? Docker caches each step. If only source changes,
# restore is skipped (already cached) — faster builds!
COPY ["src/Web/Web.csproj", "src/Web/"]
COPY ["src/PublicApi/PublicApi.csproj", "src/PublicApi/"]
COPY ["src/ApplicationCore/ApplicationCore.csproj", "src/ApplicationCore/"]
COPY ["src/Infrastructure/Infrastructure.csproj", "src/Infrastructure/"]
COPY ["src/BlazorAdmin/BlazorAdmin.csproj", "src/BlazorAdmin/"]
COPY ["src/BlazorShared/BlazorShared.csproj", "src/BlazorShared/"]
COPY ["Directory.Packages.props", "."]

# Restore NuGet packages (like npm install)
RUN dotnet restore "src/Web/Web.csproj"

# Now copy ALL source code
# (done after restore so restore step stays cached)
COPY . .

# Build and publish in Release mode
# Output goes to /app/publish folder
RUN dotnet publish "src/Web/Web.csproj" \
    -c Release \
    -o /app/publish \
    --no-restore

# ============================================================
# STAGE 2: RUNTIME
# Much smaller image — only has what's needed to RUN the app
# Not the full SDK/compiler — keeps image size small
# ============================================================
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime

WORKDIR /app

# Copy ONLY the published output from the build stage
# Everything else (source code, SDK) is left behind
COPY --from=build /app/publish .

# Tell Docker which port this app listens on (documentation)
EXPOSE 80

# Set environment to Production
ENV ASPNETCORE_ENVIRONMENT=Production

# Tell Kestrel to listen on HTTP port 80
# (Nginx or ALB will handle HTTPS outside the container)
ENV ASPNETCORE_URLS=http://+:80

# The command that runs when the container starts
ENTRYPOINT ["dotnet", "Web.dll"]
