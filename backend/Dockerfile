# Multi-stage build — Node.js 20 Alpine (dependencias y artefactos en implementación)
FROM node:20-alpine AS deps
WORKDIR /app

FROM node:20-alpine AS build
WORKDIR /app

FROM node:20-alpine AS production
WORKDIR /app
# Etapas build/run se completarán al añadir package-lock y código.
