FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

# Copy solution and project files
COPY ["CharonNotifications.sln", "."]
COPY ["CharonNotifications/CharonNotifications.csproj", "CharonNotifications/"]

# Restore dependencies
RUN dotnet restore "CharonNotifications/CharonNotifications.csproj"

# Copy everything else and build
COPY . .
WORKDIR "/src/CharonNotifications"
RUN dotnet build "CharonNotifications.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "CharonNotifications.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .

# Create logs directory
RUN mkdir -p /app/logs

ENTRYPOINT ["dotnet", "CharonNotifications.dll"]

